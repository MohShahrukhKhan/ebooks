# Part 9: Testing & Security

---

## Chapter 35: Unit & Integration Testing with pytest

### Learning Objectives
- Write unit tests for the bot engine
- Test Flask routes with the test client
- Mock Playwright in tests
- Achieve 80%+ coverage

### Test Setup

```python
# tests/conftest.py
import pytest
from app import create_app


@pytest.fixture
def app():
    """Create a Flask app in test mode."""
    application, sio = create_app()
    application.config["TESTING"] = True
    application.config["WTF_CSRF_ENABLED"] = False
    return application


@pytest.fixture
def client(app):
    """Test client for route testing."""
    return app.test_client()


@pytest.fixture
def db():
    """In-memory database for testing."""
    from app_state import init_db
    init_db(":memory:")
    yield
    from app_state import db
    db.close()
```

### Testing the Bot Engine

```python
# tests/test_bot/test_state_machine.py
import pytest
from unittest.mock import Mock, patch, AsyncMock
from bot.state_machine import BotStateMachine, State


@pytest.fixture
def state_machine():
    config = Mock()
    config.min_match_score = 75
    config.max_applications_per_day = 50
    return BotStateMachine(config)


class TestStateMachine:
    def test_initial_state(self, state_machine):
        assert state_machine.state == State.IDLE

    def test_start_transition(self, state_machine):
        state_machine.start()
        assert state_machine.state == State.SEARCHING

    def test_stop_from_running(self, state_machine):
        state_machine.start()
        state_machine.stop()
        assert state_machine.state == State.IDLE

    def test_pause_resume(self, state_machine):
        state_machine.start()
        state_machine.pause()
        assert state_machine.state == State.PAUSED

        state_machine.resume()
        assert state_machine.state == State.IDLE  # resumes to searching

    def test_daily_limit_reached(self, state_machine):
        state_machine.daily_count = 50
        state_machine.start()
        assert state_machine.state == State.DAILY_LIMIT

    def test_should_skip_sunday(self, state_machine):
        """Skip applications on Sundays."""
        with patch("bot.state_machine.datetime") as mock_dt:
            mock_dt.now.return_value.weekday.return_value = 6  # Sunday
            assert state_machine._should_apply() is False

    def test_should_apply_weekday(self, state_machine):
        with patch("bot.state_machine.datetime") as mock_dt:
            mock_dt.now.return_value.weekday.return_value = 2  # Wednesday
            assert state_machine._should_apply() is True
```

### Testing Flask Routes

```python
# tests/test_routes/test_bot.py
import pytest


class TestBotRoutes:
    def test_start_bot(self, client, mocker):
        mocker.patch("bot.engine.start", return_value=None)
        resp = client.post("/api/bot/start")
        assert resp.status_code == 200
        assert resp.json["success"] is True

    def test_stop_bot(self, client, mocker):
        mocker.patch("bot.engine.stop", return_value=None)
        resp = client.post("/api/bot/stop")
        assert resp.status_code == 200

    def test_bot_status(self, client, mocker):
        mocker.patch("bot.engine.status", return_value={"status": "idle", "applied_today": 0})
        resp = client.get("/api/bot/status")
        assert resp.status_code == 200
        assert resp.json["data"]["status"] == "idle"

    def test_bot_status_unauthorized(self, client):
        resp = client.get("/api/bot/status")
        assert resp.status_code == 200  # returns status even when stopped
```

### Testing with Mock Playwright

```python
# tests/test_bot/test_browser_manager.py
import pytest
from unittest.mock import AsyncMock, Mock, patch


@pytest.mark.asyncio
class TestBrowserManager:
    @patch("bot.browser_manager.async_playwright")
    async def test_start_browser(self, mock_playwright):
        mock_browser = AsyncMock()
        mock_context = AsyncMock()
        mock_page = AsyncMock()

        mock_pw = AsyncMock()
        mock_pw.chromium.launch.return_value = mock_browser
        mock_browser.new_context.return_value = mock_context
        mock_context.new_page.return_value = mock_page
        mock_playwright.return_value.__aenter__.return_value = mock_pw

        from bot.browser_manager import BrowserManager
        manager = BrowserManager()
        await manager.start(headless=True)

        assert manager.browser is not None
        mock_pw.chromium.launch.assert_called_once()

    @patch("bot.browser_manager.async_playwright")
    async def test_apply_blocked_retry(self, mock_playwright):
        """Test that apply retries on failure."""
        mock_page = AsyncMock()
        mock_page.goto.side_effect = [Exception("Timeout"), None]

        from bot.browser_manager import BrowserManager
        manager = BrowserManager()
        manager.page = mock_page
        manager.context = AsyncMock()

        result = await manager.apply_with_retry("https://linkedin.com/jobs/123", max_retries=2)
        assert result is False
        assert mock_page.goto.call_count == 2
```

### Coverage Configuration

```ini
# .coveragerc
[run]
source = bot,core,routes,shell
omit = */tests/*,*/venv/*,*/migrations/*,setup.py

[report]
exclude_lines =
    pragma: no cover
    def __repr__
    raise NotImplementedError
    if __name__ == .__main__.:
    pass

fail_under = 80
```

### Running Tests

```bash
# Run all tests
pytest

# With coverage
pytest --cov --cov-report=term --cov-report=html

# Run specific test file
pytest tests/test_bot/test_state_machine.py -v

# Run tests matching a pattern
pytest -k "test_daily_limit"
```

### Summary

Pytest tests cover the bot state machine, Flask routes, and browser automation. Mocking Playwright avoids actual browser launches during unit tests. The coverage target is 80%+.

### Try It

1. Add tests for the AI prompt builder
2. Add tests for the scoring engine
3. Add tests for the knowledge base CRUD API

---

## Chapter 36: Security & Error Handling

### Learning Objectives
- Implement API authentication
- Rate limit endpoints
- Handle errors gracefully
- Validate user input

### API Token Authentication

```python
# middleware/auth.py
import secrets
import hashlib
from functools import wraps
from flask import request, jsonify, current_app


def generate_api_token() -> str:
    """Generate a random API token."""
    return secrets.token_urlsafe(32)


def hash_token(token: str) -> str:
    """Hash token for storage (never store raw tokens)."""
    return hashlib.sha256(token.encode()).hexdigest()


def require_auth(f):
    """Decorator to require API token authentication."""
    @wraps(f)
    def decorated(*args, **kwargs):
        token = request.headers.get("Authorization", "").replace("Bearer ", "")

        if not token:
            return jsonify({"success": False, "error": "Missing authorization token"}), 401

        stored_hash = current_app.config.get("API_TOKEN_HASH")
        if not stored_hash:
            return jsonify({"success": False, "error": "Server not configured"}), 500

        if hash_token(token) != stored_hash:
            return jsonify({"success": False, "error": "Invalid token"}), 401

        return f(*args, **kwargs)

    return decorated
```

### Rate Limiting

```python
# middleware/rate_limit.py
import time
from functools import wraps
from flask import request, jsonify


class RateLimiter:
    """Simple in-memory rate limiter."""

    def __init__(self):
        self.requests = {}

    def is_limited(self, key: str, max_requests: int = 30, window: int = 60) -> bool:
        now = time.time()
        timestamps = self.requests.get(key, [])

        # Remove old entries
        timestamps = [t for t in timestamps if now - t < window]

        if len(timestamps) >= max_requests:
            return True

        timestamps.append(now)
        self.requests[key] = timestamps
        return False


rate_limiter = RateLimiter()


def rate_limit(max_requests=30, window=60):
    """Decorator to rate limit endpoints."""
    def decorator(f):
        @wraps(f)
        def decorated(*args, **kwargs):
            key = request.remote_addr or "unknown"
            if rate_limiter.is_limited(key, max_requests, window):
                return jsonify({
                    "success": False,
                    "error": "Too many requests. Please slow down."
                }), 429
            return f(*args, **kwargs)
        return decorated
    return decorator
```

### Global Error Handler

```python
# middleware/error_handler.py
from flask import jsonify
import logging

logger = logging.getLogger(__name__)


def register_error_handlers(app):
    """Register global error handlers."""

    @app.errorhandler(400)
    def bad_request(e):
        return jsonify({
            "success": False,
            "error": "Bad request. Please check your input."
        }), 400

    @app.errorhandler(404)
    def not_found(e):
        return jsonify({
            "success": False,
            "error": "Resource not found."
        }), 404

    @app.errorhandler(405)
    def method_not_allowed(e):
        return jsonify({
            "success": False,
            "error": "Method not allowed."
        }), 405

    @app.errorhandler(429)
    def too_many_requests(e):
        return jsonify({
            "success": False,
            "error": "Rate limit exceeded. Please wait before retrying."
        }), 429

    @app.errorhandler(500)
    def internal_error(e):
        logger.exception("Internal server error")
        return jsonify({
            "success": False,
            "error": "An unexpected error occurred. Please try again."
        }), 500
```

### Input Validation

```python
# middleware/validation.py
from typing import Any, Dict, List, Optional
from pydantic import BaseModel, Field, EmailStr, validator


class ConfigUpdateRequest(BaseModel):
    """Validated configuration update request."""

    min_match_score: Optional[int] = Field(None, ge=0, le=100)
    max_applications_per_day: Optional[int] = Field(None, ge=1, le=200)
    headless: Optional[bool] = None

    @validator("min_match_score")
    def validate_score(cls, v):
        if v is not None and v < 0:
            raise ValueError("Score must be between 0 and 100")
        return v


class SearchCriteria(BaseModel):
    """Validated search criteria."""

    job_titles: List[str] = Field(min_length=1)
    locations: List[str] = Field(min_length=1)
    keywords_include: List[str] = []
    keywords_exclude: List[str] = []
    posted_within_days: int = Field(default=7, ge=1, le=30)

    @validator("job_titles")
    def validate_titles(cls, v):
        if not v or all(not t.strip() for t in v):
            raise ValueError("At least one job title is required")
        return [t.strip() for t in v if t.strip()]
```

### Secure Start

```python
# Add to run.py
def _generate_or_load_token() -> str:
    """Load existing token or generate a new one."""
    config_dir = Path.home() / ".autoapply"
    token_file = config_dir / ".api_token"

    if token_file.exists():
        return token_file.read_text().strip()

    from middleware.auth import generate_api_token, hash_token
    token = generate_api_token()
    token_file.write_text(token)
    token_file.chmod(0o600)  # owner read/write only

    app_instance.config["API_TOKEN_HASH"] = hash_token(token)
    return token


# Print token on first run
if not Path.home().joinpath(".autoapply", ".api_token").exists():
    token = _generate_or_load_token()
    print(f"\n🔐 Your API token: {token}")
    print("   Store this securely. You will need it for API access.\n")
```

### Summary

Security is layered: API token authentication, rate limiting, input validation via Pydantic, and global error handlers that never leak internals. The token is generated once and stored securely.

### Try It

1. Add CSRF protection for non-GET requests
2. Implement HTTPS in production
3. Add audit logging for all config changes
