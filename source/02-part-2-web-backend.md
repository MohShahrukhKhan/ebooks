# Part 2: Web Backend

> **Goal:** Build the Flask web server, SQLite database, REST API, and WebSocket real-time communication layer.

---

## Chapter 4: Your First Flask Application

### Learning Objectives
- Create a Flask application factory
- Handle graceful shutdown
- Serve static files and templates
- Structure the entry point

### What is Flask?

Flask is a lightweight web framework for Python. It provides the essentials: routing, request handling, response generation, and middleware — without imposing a rigid structure. Unlike Django, Flask lets you choose your own components.

### Application Factory Pattern

Instead of a global Flask instance, we use the **factory pattern**. The `create_app()` function creates and configures the Flask instance. This allows multiple app instances (testing vs. production), clean configuration, and all registrations in one place.

```python
# app.py
import secrets
from pathlib import Path
from flask import Flask

DATA_DIR = Path.home() / ".autoapply"


def create_app() -> Flask:
    app = Flask(__name__)

    # Generate a persistent secret key
    secret_key_file = DATA_DIR / ".flask_secret"
    if not secret_key_file.exists():
        secret_key_file.write_text(secrets.token_hex(32))
        secret_key_file.chmod(0o600)

    app.secret_key = secret_key_file.read_text().strip()
    app.config["MAX_CONTENT_LENGTH"] = 16 * 1024 * 1024  # 16 MB

    # Register blueprints
    from routes.lifecycle import lifecycle_bp
    app.register_blueprint(lifecycle_bp)

    return app
```

**Why persist the secret key?** Flask uses it to sign session cookies. If it changes on every restart, existing sessions become invalid. By persisting it, sessions survive restarts.

### Flask Blueprints

A **Blueprint** is a way to organize related routes. Think of it as a mini-application within your application.

```python
# routes/__init__.py
from flask import jsonify
from typing import Any


def api_response(data: Any = None, error: str = "", status: int = 200):
    """Create a consistent API response."""
    return jsonify({
        "success": status < 400,
        "data": data,
        "error": error,
    }), status


# routes/lifecycle.py
from flask import Blueprint, render_template
from app_state import api_token

lifecycle_bp = Blueprint("lifecycle", __name__)


@lifecycle_bp.route("/")
def index():
    """Serve the main HTML page with the API token embedded."""
    return render_template("index.html", api_token=api_token)


@lifecycle_bp.route("/api/health")
def health():
    """Health check endpoint for the desktop shell."""
    return api_response({"status": "ok"})
```

### The Entry Point

```python
# run.py
import argparse
import logging
import socket
import os
from pathlib import Path
from logging.handlers import RotatingFileHandler

DATA_DIR = Path.home() / ".autoapply"


def _find_free_port(start: int = 5000, end: int = 5010) -> int:
    """Find the first available port in range [start, end]."""
    for port in range(start, end + 1):
        with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
            if s.connect_ex(("127.0.0.1", port)) != 0:
                return port
    raise RuntimeError(f"No free ports in range {start}-{end}")


def _setup_data_dirs() -> None:
    """Create required data directories."""
    dirs = [
        DATA_DIR / "profile" / "experiences",
        DATA_DIR / "profile" / "resumes",
        DATA_DIR / "profile" / "cover_letters",
        DATA_DIR / "profile" / "job_descriptions",
        DATA_DIR / "browser_profile",
        DATA_DIR / "backups",
    ]
    for d in dirs:
        d.mkdir(parents=True, exist_ok=True)

    # Write a guide file for experience files
    readme = DATA_DIR / "profile" / "experiences" / "README.txt"
    if not readme.exists():
        readme.write_text(
            "Add your experience files here (.txt format).\n"
            "Each file becomes a section in your resume.\n"
        )


def _configure_logging() -> None:
    """Set up console + rotating file logging."""
    log_file = DATA_DIR / "backend.log"
    handler = RotatingFileHandler(log_file, maxBytes=5*1024*1024, backupCount=3)
    formatter = logging.Formatter("%(asctime)s [%(levelname)s] %(name)s: %(message)s")
    handler.setFormatter(formatter)
    logging.getLogger().addHandler(handler)
    logging.getLogger().setLevel(logging.INFO)


def main() -> None:
    parser = argparse.ArgumentParser(description="AutoApply")
    parser.add_argument("--no-browser", action="store_true")
    args = parser.parse_args()

    port = int(os.environ.get("AUTOAPPLY_PORT", 0)) or _find_free_port()
    _setup_data_dirs()
    _configure_logging()

    from app import create_app
    app, sio = create_app()

    print(f"AutoApply starting at http://localhost:{port}")
    sio.run(app, host="127.0.0.1", port=port, debug=False, allow_unsafe_werkzeug=True)
```

**Why 127.0.0.1?** Binding to localhost only means the server is not accessible from other machines on the network. This is a security requirement for a local application.

### Graceful Shutdown

When the server receives SIGINT (Ctrl+C) or SIGTERM, we need to clean up:

```python
import atexit
import signal


def graceful_shutdown() -> None:
    """Clean shutdown of all components."""
    from app_state import bot_state, bot_thread, bot_scheduler, db

    print("Shutting down...")

    # 1. Stop bot
    bot_state.stop_flag = True
    if bot_thread and bot_thread.is_alive():
        bot_thread.join(timeout=10)

    # 2. Stop scheduler
    if bot_scheduler:
        bot_scheduler.stop()

    # 3. Close database
    if db:
        db.close()

    print("Shutdown complete.")


# Register handlers
atexit.register(graceful_shutdown)
signal.signal(signal.SIGINT, lambda *_: graceful_shutdown())
signal.signal(signal.SIGTERM, lambda *_: graceful_shutdown())
```

### Shared State Module

```python
# app_state.py
import threading
from typing import Optional
from db.database import Database
from bot.state import BotState

# Global singleton state — shared across Flask routes and bot thread
db: Optional[Database] = None
socketio: Optional[object] = None
api_token: str = ""
bot_state: BotState = BotState()
bot_thread: Optional[threading.Thread] = None
bot_scheduler: Optional[object] = None
login_proc: Optional[object] = None
```

### Summary

You've built the foundation of the web server: the application factory, blueprint registration, entry point with port detection, and graceful shutdown. This pattern — factory + blueprints + clean entry point — is the standard approach for Flask applications of any size.

### Try It

1. Add a new blueprint with a `/api/hello` route returning `{"message": "Hello, World!"}`
2. Modify `_find_free_port` to try ports 8080-8090
3. Add a startup message showing the actual URL

---

## Chapter 5: Configuration Management with Pydantic

### Learning Objectives
- Model configuration with Pydantic
- Load and save config from JSON
- Integrate with OS keyring for secrets
- Handle legacy config migration

### Why Pydantic?

Pydantic provides **type validation** (strings are strings, integers are integers), **serialization** (to/from JSON), **IDE support** (autocomplete for all fields), and **default values**.

### Core Configuration Models

```python
# config/settings.py
from pydantic import BaseModel, Field
from typing import Optional
from pathlib import Path


class UserProfile(BaseModel):
    firstName: str = ""
    lastName: str = ""
    email: str = ""
    phone: str = ""
    city: str = ""
    state: str = ""
    linkedin_url: str = ""
    portfolio_url: str = ""
    fallback_resume_path: str = ""

    @property
    def full_name(self) -> str:
        return f"{self.firstName} {self.lastName}".strip()

    @property
    def location(self) -> str:
        parts = [p for p in [self.city, self.state] if p]
        return ", ".join(parts)


class SearchCriteria(BaseModel):
    job_titles: list[str] = Field(default_factory=list)
    locations: list[str] = Field(default_factory=list)
    remote_only: bool = False
    salary_min: Optional[float] = None
    keywords_include: list[str] = Field(default_factory=list)
    keywords_exclude: list[str] = Field(default_factory=list)
    experience_levels: list[str] = Field(default_factory=list)


class LLMConfig(BaseModel):
    provider: str = "openai"  # anthropic, openai, google, deepseek
    api_key: str = ""
    model: str = ""


class BotConfig(BaseModel):
    enabled_platforms: list[str] = Field(default_factory=lambda: ["linkedin"])
    min_match_score: int = 75
    max_applications_per_day: int = 50
    delay_seconds: int = 45
    search_interval_seconds: int = 1800
    apply_mode: str = "review"  # full_auto, review, watch


class AppConfig(BaseModel):
    profile: UserProfile = Field(default_factory=UserProfile)
    search_criteria: SearchCriteria = Field(default_factory=SearchCriteria)
    bot: BotConfig = Field(default_factory=BotConfig)
    llm: LLMConfig = Field(default_factory=LLMConfig)
    company_blacklist: list[str] = Field(default_factory=list)
    version: str = "1"
```

### Loading and Saving Config

```python
import json
import keyring

SERVICE_NAME = "autoapply"
CONFIG_FILE = Path.home() / ".autoapply" / "config.json"


def load_config() -> AppConfig:
    """Load config from disk, with API key from keyring."""
    if not CONFIG_FILE.exists():
        return AppConfig()

    data = json.loads(CONFIG_FILE.read_text())

    # Try to get API key from OS keyring
    if "llm" in data:
        keyring_key = keyring.get_password(SERVICE_NAME, "llm_api_key")
        if keyring_key:
            data["llm"]["api_key"] = keyring_key

    # Handle legacy migration
    data = _migrate_config(data)

    return AppConfig(**data)


def save_config(config: AppConfig) -> None:
    """Save config to disk, API key to keyring."""
    data = config.model_dump()

    # Extract API key and store in keyring
    api_key = data.get("llm", {}).get("api_key", "")
    if api_key:
        try:
            keyring.set_password(SERVICE_NAME, "llm_api_key", api_key)
            data["llm"]["api_key"] = ""  # Don't store in JSON
        except Exception:
            pass  # keyring unavailable, keep in JSON

    CONFIG_FILE.write_text(json.dumps(data, indent=2))


def _migrate_config(data: dict) -> dict:
    """Handle legacy config fields."""
    profile = data.get("profile", {})

    # Migrate full_name → first + last
    if "full_name" in profile and not profile.get("firstName"):
        parts = profile.pop("full_name").split(" ", 1)
        profile["firstName"] = parts[0]
        if len(parts) > 1:
            profile["lastName"] = parts[1]

    # Migrate location → city + state
    if "location" in profile and not profile.get("city"):
        parts = profile.pop("location").split(", ", 1)
        profile["city"] = parts[0]
        if len(parts) > 1:
            profile["state"] = parts[1]

    return data


def is_first_run() -> bool:
    """Check if this is the first time the app is run."""
    return not CONFIG_FILE.exists()
```

### OS Keyring Integration

The OS keychain (macOS Keychain, Windows Credential Manager, Linux Secret Service) stores secrets encrypted at rest:

```python
import keyring
import logging

logger = logging.getLogger(__name__)


def store_secret(name: str, value: str) -> bool:
    """Store a secret in the OS keyring. Returns True on success."""
    try:
        keyring.set_password("autoapply", name, value)
        return True
    except Exception as e:
        logger.warning(f"keyring unavailable for {name}: {e}")
        return False


def get_secret(name: str) -> str:
    """Retrieve a secret from the OS keyring."""
    try:
        return keyring.get_password("autoapply", name) or ""
    except Exception:
        return ""
```

### Config API Route

```python
# routes/config.py
from flask import Blueprint, request
from config.settings import load_config, save_config, is_first_run
from . import api_response
from core.ai_engine import validate_api_key

config_bp = Blueprint("config", __name__, url_prefix="/api/config")


@config_bp.route("/", methods=["GET"])
def get_config():
    """Return the full configuration."""
    config = load_config()
    # Never send the API key to the frontend
    data = config.model_dump()
    data["llm"]["api_key"] = "***masked***"
    return api_response(data)


@config_bp.route("/", methods=["PUT"])
def update_config():
    """Update configuration."""
    data = request.get_json()
    if not data:
        return api_response(error="No data provided", status=400)

    # Merge with existing config
    current = load_config()
    updated = current.model_copy(update=data)
    save_config(updated)

    return api_response({"status": "saved"})


@config_bp.route("/setup/status")
def setup_status():
    """Check if the setup wizard is complete."""
    config = load_config()
    complete = bool(
        config.profile.email
        and config.search_criteria.job_titles
        and config.search_criteria.locations
    )
    return api_response({"complete": complete})


@config_bp.route("/ai/validate", methods=["POST"])
def validate_ai():
    """Validate an AI provider API key."""
    data = request.get_json()
    provider = data.get("provider", "")
    api_key = data.get("api_key", "")
    valid = validate_api_key(provider, api_key)
    return api_response({"valid": valid})
```

### Summary

Pydantic gives us validated, self-documenting configuration. The OS keyring keeps API keys secure. Legacy migration ensures backward compatibility. The config system is the source of truth for the entire application.

### Try It

1. Add a `ScheduleConfig` model with `enabled`, `days_of_week` (list[int]), `start_time`, `end_time`
2. Add a `validate()` method to `LLMConfig` that checks the provider name
3. Add config versioning — if the file version doesn't match, apply defaults for missing fields

---

## Chapter 6: SQLite Database Design and CRUD

### Learning Objectives
- Design a normalized schema
- Implement thread-safe CRUD operations
- Build analytics queries
- Handle database migrations

### Why SQLite?

SQLite is embedded, requires no server process, stores everything in a single file, and is included in Python's standard library. For a local desktop application with a single user, it's the perfect choice.

### Schema Design

```sql
CREATE TABLE IF NOT EXISTS applications (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    external_id TEXT NOT NULL,
    platform TEXT NOT NULL,
    title TEXT NOT NULL,
    company TEXT NOT NULL,
    location TEXT DEFAULT '',
    salary TEXT DEFAULT '',
    url TEXT DEFAULT '',
    match_score REAL DEFAULT 0.0,
    status TEXT DEFAULT 'applied',
    resume_path TEXT DEFAULT '',
    cover_letter_path TEXT DEFAULT '',
    description_path TEXT DEFAULT '',
    applied_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    notes TEXT DEFAULT '',
    UNIQUE(external_id, platform)
);

CREATE TABLE IF NOT EXISTS feed_events (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    event_type TEXT NOT NULL,
    job_title TEXT DEFAULT '',
    company TEXT DEFAULT '',
    platform TEXT DEFAULT '',
    message TEXT DEFAULT '',
    score REAL DEFAULT 0.0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS resume_versions (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    application_id INTEGER REFERENCES applications(id),
    md_path TEXT DEFAULT '',
    pdf_path TEXT DEFAULT '',
    match_score REAL DEFAULT 0.0,
    llm_provider TEXT DEFAULT '',
    llm_model TEXT DEFAULT '',
    is_favorite INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS knowledge_base (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    category TEXT NOT NULL,
    text TEXT NOT NULL,
    subsection TEXT DEFAULT '',
    job_types TEXT DEFAULT '',
    tags TEXT DEFAULT '',
    is_active INTEGER DEFAULT 1,
    effectiveness_score REAL DEFAULT 0.0,
    usage_count INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX IF NOT EXISTS idx_applications_status ON applications(status);
CREATE INDEX IF NOT EXISTS idx_applications_platform ON applications(platform);
CREATE INDEX IF NOT EXISTS idx_applications_applied_at ON applications(applied_at);
CREATE INDEX IF NOT EXISTS idx_kb_category ON knowledge_base(category);
```

### The Database Class

We encapsulate all database operations in a single `Database` class. This is the **Repository pattern**.

```python
# db/database.py
import sqlite3
import threading
from pathlib import Path
from typing import Optional


class Database:
    """Thread-safe SQLite database with per-thread connections."""

    def __init__(self, db_path: Path) -> None:
        self.db_path = db_path
        self._local = threading.local()
        self._lock = threading.Lock()
        self._init_schema()

    def _get_conn(self) -> sqlite3.Connection:
        """Get connection for current thread (lazy, one per thread)."""
        if not hasattr(self._local, "conn") or self._local.conn is None:
            self._local.conn = sqlite3.connect(str(self.db_path))
            self._local.conn.row_factory = sqlite3.Row
            self._local.conn.execute("PRAGMA journal_mode=WAL")
            self._local.conn.execute("PRAGMA foreign_keys=ON")
        return self._local.conn

    def _init_schema(self) -> None:
        with self._lock:
            conn = self._get_conn()
            conn.executescript(SCHEMA_SQL)
            conn.commit()

    def execute(self, sql: str, params: tuple = ()) -> sqlite3.Cursor:
        with self._lock:
            conn = self._get_conn()
            cursor = conn.execute(sql, params)
            conn.commit()
            return cursor

    def fetchone(self, sql: str, params: tuple = ()) -> Optional[sqlite3.Row]:
        return self._get_conn().execute(sql, params).fetchone()

    def fetchall(self, sql: str, params: tuple = ()) -> list[sqlite3.Row]:
        return self._get_conn().execute(sql, params).fetchall()

    def close(self) -> None:
        if hasattr(self._local, "conn") and self._local.conn:
            self._local.conn.close()
```

**Why WAL mode?** Write-Ahead Logging allows concurrent reads while writing. Without it, a read waits for a write to complete.

### Application CRUD

```python
def save_application(self, app_data: dict) -> int:
    sql = """
        INSERT INTO applications (external_id, platform, title, company,
            location, salary, url, match_score, status, resume_path,
            cover_letter_path, description_path)
        VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
        ON CONFLICT(external_id, platform) DO UPDATE SET
            status = excluded.status,
            resume_path = excluded.resume_path,
            cover_letter_path = excluded.cover_letter_path,
            description_path = excluded.description_path
    """
    cursor = self.execute(sql, (
        app_data["external_id"], app_data["platform"],
        app_data["title"], app_data["company"],
        app_data.get("location", ""), app_data.get("salary", ""),
        app_data.get("url", ""), app_data.get("match_score", 0.0),
        app_data.get("status", "applied"),
        app_data.get("resume_path", ""),
        app_data.get("cover_letter_path", ""),
        app_data.get("description_path", ""),
    ))
    return cursor.lastrowid


def get_applications(self, page: int = 1, per_page: int = 20,
                     status: Optional[str] = None,
                     platform: Optional[str] = None) -> tuple[list[dict], int]:
    """Get paginated applications with optional filters."""
    where = ["1=1"]
    params: list = []

    if status:
        where.append("status = ?")
        params.append(status)
    if platform:
        where.append("platform = ?")
        params.append(platform)

    count = self.fetchone(
        f"SELECT COUNT(*) FROM applications WHERE {' AND '.join(where)}",
        tuple(params)
    )[0]

    offset = (page - 1) * per_page
    rows = self.fetchall(
        f"SELECT * FROM applications WHERE {' AND '.join(where)} "
        f"ORDER BY applied_at DESC LIMIT ? OFFSET ?",
        tuple(params + [per_page, offset])
    )

    return [dict(r) for r in rows], count
```

### Analytics Queries

```python
def get_analytics_summary(self) -> dict:
    """Get aggregated application statistics."""
    row = self.fetchone("""
        SELECT
            COUNT(*) as total,
            SUM(CASE WHEN status = 'applied' THEN 1 ELSE 0 END) as applied,
            SUM(CASE WHEN status = 'error' THEN 1 ELSE 0 END) as errors,
            SUM(CASE WHEN status = 'skipped' THEN 1 ELSE 0 END) as skipped,
            COUNT(DISTINCT company) as unique_companies,
            ROUND(AVG(match_score), 1) as avg_score
        FROM applications
    """)
    return dict(row) if row else {}


def get_daily_analytics(self, days: int = 30) -> list[dict]:
    """Get application counts by day for charting."""
    rows = self.fetchall("""
        SELECT DATE(applied_at) as date,
               COUNT(*) as total,
               SUM(CASE WHEN status = 'applied' THEN 1 ELSE 0 END) as applied
        FROM applications
        WHERE applied_at >= DATE('now', ?)
        GROUP BY DATE(applied_at)
        ORDER BY date
    """, (f"-{days} days",))
    return [dict(r) for r in rows]
```

### Database Migrations

```python
def get_schema_version(self) -> int:
    row = self.fetchone(
        "SELECT value FROM meta WHERE key = 'schema_version'"
    )
    return int(row["value"]) if row else 0


def run_migrations(self) -> None:
    """Apply pending migrations in order."""
    version = self.get_schema_version()

    migrations = [
        (1, "ALTER TABLE applications ADD COLUMN notes TEXT DEFAULT ''"),
        (2, "CREATE TABLE IF NOT EXISTS portal_credentials (...)"),
    ]

    for mig_version, sql in migrations:
        if version < mig_version:
            self.execute(sql)
            self.execute(
                "INSERT OR REPLACE INTO meta (key, value) VALUES ('schema_version', ?)",
                (str(mig_version),)
            )
```

### Summary

SQLite with thread-local connections provides a safe, embedded database. The `Database` class encapsulates all SQL operations behind a clean API. Analytics queries aggregate data for the dashboard. Migrations handle schema evolution.

### Try It

1. Add a `notes` field to the applications table
2. Write a query returning the top 5 companies by application count
3. Implement `delete_application()` with cascade deletion of related resume versions

---

## Chapter 7: Flask Blueprints and API Design

### Learning Objectives
- Structure routes with blueprints
- Design a consistent API response format
- Serve generated files
- Handle errors consistently

### API Response Envelope

Every API response follows a consistent format:

```python
from flask import jsonify
from typing import Any


def api_response(data: Any = None, error: str = "", status: int = 200):
    """Create a consistent API response."""
    return jsonify({
        "success": status < 400,
        "data": data,
        "error": error,
    }), status
```

The frontend always expects this shape:
```json
{"success": true, "data": {...}, "error": ""}
{"success": false, "data": null, "error": "Order not found"}
```

### Blueprint Organization

| Blueprint | Prefix | Purpose |
|-----------|--------|---------|
| `bot` | `/api/bot/` | Start/pause/stop bot, review decisions |
| `applications` | `/api/applications/` | View, filter, export |
| `config` | `/api/config/` | Read/write configuration |
| `profile` | `/api/profile/` | Manage experience files |
| `login` | `/api/login/` | Open/close login browser |
| `analytics` | `/api/analytics/` | Dashboard statistics |

### Blueprint Example

```python
# routes/applications.py
from flask import Blueprint, request, Response, send_file
from app_state import db
from . import api_response
from pathlib import Path

applications_bp = Blueprint("applications", __name__, url_prefix="/api/applications")


@applications_bp.route("/")
def list_applications():
    page = request.args.get("page", 1, type=int)
    per_page = request.args.get("per_page", 20, type=int)
    status = request.args.get("status")
    platform = request.args.get("platform")

    apps, total = db.get_applications(page, per_page, status, platform)

    return api_response({
        "applications": apps,
        "total": total,
        "page": page,
        "per_page": per_page,
        "total_pages": (total + per_page - 1) // per_page,
    })


@applications_bp.route("/<int:app_id>", methods=["PATCH"])
def update_application(app_id: int):
    data = request.get_json()
    if not data or "status" not in data:
        return api_response(error="status field required", status=400)

    db.execute(
        "UPDATE applications SET status = ? WHERE id = ?",
        (data["status"], app_id)
    )
    return api_response({"id": app_id, "status": data["status"]})


@applications_bp.route("/export")
def export_csv():
    """Export applications as CSV."""
    apps, _ = db.get_applications(page=1, per_page=10000)

    import io
    import csv
    output = io.StringIO()
    writer = csv.DictWriter(output, fieldnames=[
        "title", "company", "location", "status", "match_score", "applied_at"
    ])
    writer.writeheader()
    writer.writerows(apps)

    return Response(
        output.getvalue(),
        mimetype="text/csv",
        headers={"Content-Disposition": "attachment;filename=applications.csv"}
    )


@applications_bp.route("/<int:app_id>/resume")
def serve_resume(app_id: int):
    row = db.fetchone(
        "SELECT resume_path FROM applications WHERE id = ?", (app_id,)
    )
    if not row or not row["resume_path"]:
        return api_response(error="Resume not found", status=404)

    return send_file(
        Path(row["resume_path"]),
        mimetype="application/pdf",
        as_attachment=False,
    )
```

### Error Handlers

```python
def register_error_handlers(app):
    @app.errorhandler(400)
    def bad_request(e):
        return api_response(error="Bad request", status=400)

    @app.errorhandler(404)
    def not_found(e):
        return api_response(error="Resource not found", status=404)

    @app.errorhandler(413)
    def too_large(e):
        return api_response(error="File too large (max 16 MB)", status=413)

    @app.errorhandler(429)
    def too_many_requests(e):
        return api_response(error="Rate limit exceeded", status=429)

    @app.errorhandler(500)
    def server_error(e):
        return api_response(error="Internal server error", status=500)
```

### Registering Blueprints

```python
def create_app():
    app = Flask(__name__)

    from routes.bot import bot_bp
    from routes.applications import applications_bp
    from routes.config import config_bp
    from routes.profile import profile_bp
    from routes.login import login_bp
    from routes.analytics import analytics_bp
    from routes.lifecycle import lifecycle_bp
    from routes.resumes import resumes_bp
    from routes.knowledge_base import kb_bp

    app.register_blueprint(lifecycle_bp)       # / (root)
    app.register_blueprint(bot_bp)             # /api/bot/
    app.register_blueprint(applications_bp)    # /api/applications/
    app.register_blueprint(config_bp)          # /api/config/
    app.register_blueprint(profile_bp)         # /api/profile/
    app.register_blueprint(login_bp)           # /api/login/
    app.register_blueprint(analytics_bp)       # /api/analytics/
    app.register_blueprint(resumes_bp)         # /api/resumes/
    app.register_blueprint(kb_bp)              # /api/kb/

    register_error_handlers(app)

    return app
```

### Summary

Blueprints organize related routes, the API envelope provides consistent responses, file serving delivers generated documents, and error handlers ensure graceful error responses.

### Try It

1. Add a new blueprint for managing company blacklists with CRUD endpoints
2. Implement full pagination metadata (total_pages, has_next, has_prev)
3. Add a `DELETE /api/applications/:id` endpoint

---

## Chapter 8: Real-Time Communication with WebSockets

### Learning Objectives
- Set up Flask-SocketIO with gevent
- Emit events from the bot thread
- Handle client connections
- Implement real-time status updates

### Why WebSockets?

HTTP is request-response: the client asks, the server answers. But the bot needs to push updates to the browser as they happen ("Found a job!", "Applied!", "Error!"). WebSockets provide a persistent, bi-directional channel.

### Flask-SocketIO Setup

```python
from flask_socketio import SocketIO, emit


def create_app():
    app = Flask(__name__)

    sio = SocketIO(
        app,
        async_mode="gevent",
        cors_allowed_origins=["http://localhost:*", "http://127.0.0.1:*"],
        logger=False,
        engineio_logger=False,
    )

    # Store socketio in shared state
    from app_state import socketio as state_sio
    state_sio = sio

    return app, sio
```

### SocketIO Events

```python
# routes/lifecycle.py
from flask_socketio import emit


@sio.on("connect")
def handle_connect():
    """Client connected. Send current bot status."""
    from app_state import bot_state
    emit("bot_status", bot_state.get_status_dict())
```

### Emitting from the Bot Thread

The bot runs in a background thread. We create an emit function and pass it to the bot:

```python
def _make_emit_func(sio: SocketIO):
    """Create an emit function for the bot thread to use."""
    def emit_event(event: str, data: dict) -> None:
        try:
            sio.emit(event, data)
        except Exception:
            pass  # Client may have disconnected
    return emit_event
```

Inside the bot (Chapter 24), this function is called to push real-time updates:

```python
def run_bot(state, config, db, emit_func):
    # ...
    emit_func("feed_event", {
        "type": "FOUND",
        "job_title": job.title,
        "company": job.company,
        "platform": job.platform,
        "score": scored.score,
        "message": f"Found: {job.title} at {job.company}",
    })
    emit_func("bot_status", state.get_status_dict())
```

### Client-Side (Socket.IO JS)

```javascript
// static/js/socket.js
import { io } from "https://cdnjs.cloudflare.com/ajax/libs/socket.io/4.7.4/socket.io.min.js";

let socket;

export function initSocket() {
    socket = io({
        transports: ["websocket", "polling"],
    });

    socket.on("connect", () => {
        console.log("Connected to bot");
    });

    socket.on("bot_status", (status) => {
        updateBotUI(status);
    });

    socket.on("feed_event", (event) => {
        addFeedItem(event);
    });
}
```

### Summary

WebSockets enable real-time communication between the bot thread and the browser. Flask-SocketIO with gevent handles concurrency. The emit function pattern lets the bot thread push events without knowing about SocketIO internals.

### Try It

1. Add a "bot_error" SocketIO event for error details
2. Implement a `/api/bot/test-emit` endpoint that emits a test feed_event
3. Add reconnection logic on the client side

---

## Chapter 9: Middleware — Authentication, Rate Limiting, and Security

### Learning Objectives
- Implement token-based API authentication
- Add rate limiting with a token bucket
- Set security headers
- Prevent path traversal

### API Authentication

```python
import secrets
from pathlib import Path
from functools import wraps
from flask import request, jsonify

DATA_DIR = Path.home() / ".autoapply"


def _load_or_create_token() -> str:
    """Load existing token or generate a new one."""
    token_file = DATA_DIR / ".api_token"
    if token_file.exists():
        return token_file.read_text().strip()

    token = secrets.token_hex(32)
    token_file.write_text(token)
    token_file.chmod(0o600)
    return token


def require_auth(f):
    """Decorator that requires a valid Bearer token."""
    @wraps(f)
    def decorated(*args, **kwargs):
        if os.environ.get("AUTOAPPLY_DEV"):
            return f(*args, **kwargs)

        auth = request.headers.get("Authorization", "")
        if not auth.startswith("Bearer ") or auth[7:] != api_token:
            return jsonify({"success": False, "error": "Unauthorized"}), 401

        return f(*args, **kwargs)
    return decorated
```

### Token Bucket Rate Limiter

```python
import time
import threading


class TokenBucket:
    """Thread-safe token bucket rate limiter."""

    def __init__(self, rate: float, burst: int):
        self.rate = rate
        self.burst = burst
        self.tokens = burst
        self.last_refill = time.monotonic()
        self._lock = threading.Lock()

    def consume(self, tokens: int = 1) -> bool:
        with self._lock:
            now = time.monotonic()
            elapsed = now - self.last_refill
            self.tokens = min(self.burst, self.tokens + elapsed * self.rate)
            self.last_refill = now

            if self.tokens >= tokens:
                self.tokens -= tokens
                return True
            return False
```

### Security Headers

```python
@app.after_request
def add_security_headers(response):
    response.headers["X-Content-Type-Options"] = "nosniff"
    response.headers["X-Frame-Options"] = "DENY"
    response.headers["X-XSS-Protection"] = "1; mode=block"
    response.headers["Referrer-Policy"] = "strict-origin-when-cross-origin"
    response.headers["Cache-Control"] = "no-store"
    return response
```

### Path Traversal Prevention

```python
from pathlib import Path


def safe_path(base_dir: Path, user_path: str) -> Path:
    """Prevent path traversal attacks."""
    full_path = (base_dir / user_path).resolve()
    if not str(full_path).startswith(str(base_dir.resolve())):
        raise ValueError("Path traversal detected")
    return full_path
```

### Complete Middleware Registration

```python
def register_middleware(app, rate_limiter):
    @app.before_request
    def check_auth():
        if request.path.startswith("/api/") and \
           request.path != "/api/health":
            auth = request.headers.get("Authorization", "")
            if not auth.startswith("Bearer ") or \
               auth[7:] != app_state.api_token:
                return jsonify({"error": "Unauthorized"}), 401

    @app.before_request
    def check_rate_limit():
        if request.path.startswith("/api/"):
            key = f"{request.remote_addr}:{request.endpoint}"
            if not rate_limiter.check(key):
                return jsonify({"error": "Rate limit exceeded"}), 429
```

### Summary

Token-based auth keeps the API secure. Rate limiting prevents abuse. Security headers protect against common attacks. Path validation prevents file traversal.

### Try It

1. Add a rate limit for the bot start endpoint (max 5 starts per minute)
2. Implement CORS headers restricted to localhost origins
3. Add a Content-Security-Policy header
