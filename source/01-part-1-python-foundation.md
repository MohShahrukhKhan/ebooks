# Part 1: Python Foundation

> **Goal:** Set up your development environment and learn the Python concepts you'll need for this project.

---

## Chapter 1: Your Development Environment

### Learning Objectives
- Install Python 3.11+
- Set up a virtual environment
- Install project dependencies
- Understand the project structure

### Installing Python

**macOS (Homebrew):**
```bash
brew install python@3.12
```

**Windows (Chocolatey):**
```powershell
choco install python312
```

**Linux (apt):**
```bash
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt update
sudo apt install python3.12 python3.12-venv
```

Verify the installation:
```bash
python3.12 --version
# Output: Python 3.12.x
```

### Virtual Environments

A virtual environment creates an isolated Python environment for your project. This prevents dependency conflicts between projects.

```bash
# Create a virtual environment
python3.12 -m venv venv

# Activate it (macOS/Linux)
source venv/bin/activate

# Activate it (Windows)
venv\Scripts\activate

# Your terminal prompt should now show (venv)
```

Once activated, `python` and `pip` point to your virtual environment, not the system Python.

**Why virtual environments?** Without them, installing project A's dependencies could break project B. Each project gets its own isolated environment.

### Project Structure

Here is the complete project structure we will build:

```
AutoApply/
├── app.py                  # Flask application
├── app_state.py            # Shared state (singleton)
├── run.py                  # Entry point
├── setup_env.py            # One-time setup
├── pyproject.toml          # Project metadata
│
├── config/
│   ├── __init__.py
│   └── settings.py         # Configuration models
│
├── db/
│   ├── __init__.py
│   ├── database.py         # SQLite operations
│   └── models.py           # Data models
│
├── core/
│   ├── ai_engine.py         # LLM abstraction
│   ├── filter.py            # Job scoring
│   ├── resume_renderer.py   # PDF generation
│   ├── knowledge_base.py    # Experience management
│   ├── jd_analyzer.py       # Job description analysis
│   ├── resume_scorer.py     # TF-IDF scoring
│   ├── resume_assembler.py  # Resume assembly
│   ├── scheduler.py         # Time-based scheduling
│   └── ... (more modules)
│
├── bot/
│   ├── bot.py               # Main bot loop
│   ├── browser.py           # Playwright manager
│   ├── search/              # Job search scrapers
│   └── apply/               # Application form fillers
│
├── routes/                  # Flask API routes
├── static/                  # Frontend assets
├── templates/               # HTML templates
├── shell/                   # Desktop shell
└── tests/                   # Test suite
```

**Why this structure?** Every directory has a single responsibility:
- `config/` — Configuration only
- `db/` — Database only
- `core/` — Business logic only
- `bot/` — Automation only
- `routes/` — HTTP API only
- `static/` — Frontend only

This separation means you can change the database without touching the bot code, or change the frontend without touching the backend.

### Installing Dependencies

Create `requirements.txt`:

```txt
flask>=3.0
flask-socketio>=5.3
playwright>=1.40
pydantic>=2.5
reportlab>=4.0
requests>=2.31
keyring>=25.0
apscheduler>=3.10
httpx>=0.25
python-engineio>=4.8
python-socketio>=5.10
gevent>=23.9
gevent-websocket>=0.10
jinja2>=3.1.2
PyPDF2>=3.0
python-docx>=1.1
pywebview>=5.0
pystray>=0.19
Pillow>=10.0
```

Install them:

```bash
pip install -r requirements.txt
playwright install chromium
```

### Understanding the Dependencies

| Library | Purpose |
|---------|---------|
| **Flask** | Web framework — serves the dashboard UI and REST API |
| **Flask-SocketIO** | WebSocket support — real-time bot status updates |
| **Playwright** | Browser automation — searches and applies to jobs |
| **Pydantic** | Configuration validation — type-safe settings |
| **ReportLab** | PDF generation — creates ATS-friendly resumes |
| **Keyring** | OS keychain access — secure API key storage |
| **APScheduler** | Job scheduling — runs the bot on a schedule |
| **gevent** | Async workers — handles WebSocket concurrency |

### Summary

You now have a working Python environment with all dependencies installed. The virtual environment keeps your project isolated. The project structure is organized into clear, focused modules.

### Try It

1. Create a virtual environment and activate it
2. Install the dependencies from `requirements.txt`
3. Run `playwright install chromium` to download the browser
4. Verify everything works: `python -c "import flask; print(flask.__version__)"`

---

## Chapter 2: Python Essentials for This Project

### Learning Objectives
- Type hints and dataclasses
- Context managers
- Threading basics
- File I/O patterns
- Error handling best practices

This chapter covers the Python features you'll use most throughout this project. If you're already comfortable with these, feel free to skim.

### Type Hints

Python 3.11+ has excellent type hint support. We use types everywhere for code clarity and IDE support.

```python
# Basic types
name: str = "Alice"
age: int = 30
is_active: bool = True
salary: float = 120000.0

# Collections
titles: list[str] = ["Software Engineer", "Senior Developer"]
config: dict[str, object] = {"key": "value", "count": 42}

# Optional values
from typing import Optional
middle_name: Optional[str] = None  # Can be str or None

# Union types (Python 3.10+)
result: str | int = "success"  # Union using | operator
result2: str | int = 42

# Callable types
from collections.abc import Callable
handler: Callable[[str, int], bool]  # Function taking str,int, returning bool
```

**Why type hints?** They make code self-documenting. Your IDE can autocomplete fields, catch type errors before runtime, and provide better code navigation.

### Dataclasses

Dataclasses are concise classes that automatically generate `__init__`, `__repr__`, `__eq__`, and `__hash__`:

```python
from dataclasses import dataclass, field
from uuid import uuid4

@dataclass
class RawJob:
    title: str
    company: str
    location: str
    salary: str
    description: str
    apply_url: str
    platform: str        # "linkedin" or "indeed"
    external_id: str     # Unique ID from the platform
    posted_at: str       # ISO date string

@dataclass
class ScoredJob:
    id: str = field(default_factory=lambda: str(uuid4()))
    raw: RawJob
    score: float = 0.0
    pass_filter: bool = True
    skip_reason: str = ""

# Usage
job = RawJob(
    title="Software Engineer",
    company="Google",
    location="Mountain View, CA",
    salary="$150K-$200K",
    description="...",
    apply_url="https://linkedin.com/jobs/view/123",
    platform="linkedin",
    external_id="123",
    posted_at="2026-01-15",
)
print(job.title)  # "Software Engineer"
```

**Dataclasses vs regular classes:** 40 lines of boilerplate become 10 lines of dataclass. The `field()` function provides defaults and factory functions (like `uuid4()` for unique IDs).

### Context Managers

Context managers (`with` statements) ensure proper resource cleanup even when errors occur:

```python
# File handling
with open("data.txt", "r") as f:
    content = f.read()
# File is automatically closed here, even if an error occurred

# Custom context manager
from contextlib import contextmanager

@contextmanager
def temporary_env(key: str, value: str):
    """Temporarily set an environment variable."""
    import os
    old_value = os.environ.get(key)
    os.environ[key] = value
    try:
        yield
    finally:
        if old_value is None:
            del os.environ[key]
        else:
            os.environ[key] = old_value

# Usage
with temporary_env("DEBUG", "1"):
    assert os.environ["DEBUG"] == "1"
# Environment is restored here
```

**Where we use this pattern:** Database connections, file operations, browser sessions — anything that needs cleanup after use.

### Threading Basics

The bot runs in a background thread so the web server remains responsive:

```python
import threading
import time
from dataclasses import dataclass, field

@dataclass
class BotState:
    status: str = "stopped"  # stopped, running, paused
    stop_flag: bool = False
    _lock: threading.Lock = field(default_factory=threading.Lock, repr=False)

    # Review gate - blocks bot until user decides
    review_event: threading.Event = field(default_factory=threading.Event, repr=False)
    review_decision: str = ""

    def set_review_decision(self, decision: str) -> None:
        with self._lock:
            self.review_decision = decision
        self.review_event.set()

    def wait_for_review(self, timeout: float = 300) -> str:
        self.review_event.wait(timeout)
        self.review_event.clear()
        with self._lock:
            decision = self.review_decision
            self.review_decision = ""
        return decision

    def get_status_dict(self) -> dict:
        with self._lock:
            return {
                "status": self.status,
                "stop_flag": self.stop_flag,
            }
```

**Key threading patterns:**
- `threading.Lock` — Prevents race conditions when multiple threads access shared data
- `threading.Event` — Allows one thread to signal another (used for review/login gates)
- `threading.Thread` — Runs a function in a separate thread

### File I/O Patterns

```python
from pathlib import Path

# Path operations (cross-platform)
data_dir = Path.home() / ".autoapply"
experiences_dir = data_dir / "profile" / "experiences"

# mkdir with parents creates all intermediate directories
experiences_dir.mkdir(parents=True, exist_ok=True)

# Read all text files in a directory
def read_all_experience_files(directory: Path) -> str:
    """Read and concatenate all .txt files, sorted alphabetically."""
    parts: list[str] = []
    for path in sorted(directory.glob("*.txt")):
        if path.name == "README.txt":
            continue
        parts.append(f"# {path.stem}\n{path.read_text()}")
    return "\n\n".join(parts)

# Safe file writing (atomic)
def safe_write(path: Path, content: str) -> None:
    """Atomic write: write to temp file, then rename."""
    temp = path.with_suffix(".tmp")
    temp.write_text(content)
    temp.rename(path)  # Atomic on most filesystems

# Secure file permissions
secret_file = data_dir / ".api_token"
secret_file.touch(mode=0o600, exist_ok=True)  # Owner read/write only
```

### Error Handling

```python
import logging

logger = logging.getLogger(__name__)


class OrderNotFoundException(Exception):
    """Raised when an order is not found in the database."""

    def __init__(self, order_id: int) -> None:
        self.order_id = order_id
        super().__init__(f"Order not found: id={order_id}")


# Function-level handling
def find_order(order_id: int) -> Order:
    order = database.get(order_id)
    if order is None:
        raise OrderNotFoundException(order_id)
    return order


# Graceful degradation with retries
def invoke_llm(prompt: str, config, max_retries: int = 3) -> str:
    """Call LLM with exponential backoff retry."""
    import time

    for attempt in range(max_retries):
        try:
            return _call_llm(prompt, config)
        except RateLimitError as e:
            if attempt == max_retries - 1:
                raise
            wait = 2 ** attempt  # 1, 2, 4 seconds
            logger.warning(f"Rate limited, retrying in {wait}s: {e}")
            time.sleep(wait)
        except ServerError as e:
            if attempt == max_retries - 1:
                raise
            wait = 2 ** attempt
            logger.warning(f"Server error, retrying in {wait}s: {e}")
            time.sleep(wait)
```

**Error handling principles we follow:**
1. **Be specific** — Catch specific exceptions, not `Exception`
2. **Provide context** — Include IDs and details in error messages
3. **Fail gracefully** — Retry transient failures
4. **Log everything** — Use structured logging
5. **Never swallow errors silently**

### Summary

You've reviewed the Python features you'll use throughout this book. Type hints make code self-documenting. Dataclasses reduce boilerplate. Context managers ensure cleanup. Threading enables concurrent operations. Proper error handling makes the application robust.

### Try It

1. Write a dataclass for a `JobApplication` with fields: company, title, status, applied_date
2. Write a context manager that measures and logs execution time of a block
3. Write a thread-safe counter class using `threading.Lock`

---

## Chapter 3: Understanding the Project Architecture

### Learning Objectives
- Understand the high-level architecture
- Learn the data flow through the system
- Identify the key design patterns

Before writing code, you need to understand how the pieces fit together.

### High-Level Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                      YOUR MACHINE                             │
│                                                               │
│  ┌────────────┐    ┌──────────────┐    ┌────────────────┐    │
│  │  Flask      │    │  Bot Engine  │    │  SQLite        │    │
│  │  Web Server │◄──►│  (Thread)    │◄──►│  Database      │    │
│  │  (127.0.0.1)│    │              │    │  (~/.autoapply)│    │
│  └──────┬─────┘    └──────┬───────┘    └────────────────┘    │
│         │                 │                                    │
│         │                 │ (Playwright)                       │
│         │                 ├──► LinkedIn                        │
│         │                 ├──► Indeed                          │
│         │                 ├──► Greenhouse/Lever/Workday/Ashby  │
│         │                 │                                    │
│         │                 │ (HTTPS)                            │
│         │                 ├──► Anthropic/OpenAI/Gemini/DeepSeek│
│         │                 │                                    │
│  ┌──────┴─────┐                                                │
│  │  Browser   │                                                │
│  │  (Web UI)  │                                                │
│  └────────────┘                                                │
└──────────────────────────────────────────────────────────────┘
```

### The 6-Stage Pipeline

The application processes jobs through a 6-stage pipeline:

```
SEARCH → SCORE → FILTER → GENERATE → APPLY → TRACK
```

**Stage 1: SEARCH**
Playwright navigates LinkedIn and Indeed, iterates over configured job titles × locations, extracts job cards (title, company, location, salary, description, URL), and yields `RawJob` objects one at a time.

**Stage 2: SCORE**
Each `RawJob` is scored 0-100 based on:
- Title match: 35 points max (exact match or partial word overlap)
- Salary match: 20 points max (meets minimum threshold)
- Location match: 20 points max (remote, city, state)
- Keyword match: 25 points max (+5 per matching keyword)

Hard disqualifiers drop the score to 0: duplicate job, blacklisted company, excluded keywords.

**Stage 3: FILTER**
Jobs below `min_match_score` (default 75) are skipped. Filtered jobs are recorded in the database as skipped. The user sees a real-time feed of filtered vs. passing jobs.

**Stage 4: GENERATE**
Two-phase document generation:
- **Phase 1 (KB):** If the user has a Knowledge Base, entries are scored via TF-IDF cosine similarity against the job description. Top entries are selected, assembled into a structured context, and sent to the LLM.
- **Phase 2 (Fallback):** Experience files are read, concatenated, and sent to the LLM.
- **Phase 3:** LLM output is ingested back into the KB for future reuse (0 API calls for similar jobs).

The LLM returns Markdown. ReportLab renders it to PDF. A cover letter is also generated.

**Stage 5: APPLY**
The URL is analyzed to detect the ATS platform. The appropriate applier is selected:
- LinkedIn Easy Apply
- Indeed Quick Apply
- Greenhouse, Lever, Workday, Ashby

The applier navigates forms, fills fields, uploads resume, and submits. If a login wall is encountered, the bot pauses and signals the user to log in manually.

**Stage 6: TRACK**
Every application is saved to SQLite with job details, match score, generated document paths, and status. Real-time events are pushed to the browser via WebSocket.

### Communication Between Components

```
┌──────────┐         ┌──────────┐         ┌──────────┐
│  Browser │◄────────│ Flask    │◄────────│  Bot     │
│  (UI)    │  SocketIO│ Server  │  Thread  │  (Worker)│
└──────────┘         └──────────┘         └──────────┘
      │                    │                    │
      │  HTTP API          │  Shared State      │  API Calls
      │  (Start/Stop/      │  (app_state)       │  (LinkedIn,
      │   Review/Load)     │  db, socketio,      │   AI, etc.)
      └───────────────────►│  bot_state          │
                           └────────────────────►┘
```

**Key insight:** The bot runs in a background thread. It communicates with the frontend via:
1. **SocketIO events** — Real-time push (bot found a job, applied, error, needs review)
2. **Shared state** — The bot reads flags set by HTTP API calls (stop, pause, review decision)

### Key Design Patterns

| Pattern | Where Used | Why |
|---------|-----------|-----|
| **Factory** | `app.py:create_app()` | Creates a fully configured Flask app with all registrations |
| **Singleton** | `app_state.py` | Shared mutable state accessed by Flask routes and bot thread |
| **Blueprint** | All `routes/*.py` | Organizes routes into logical groups |
| **Strategy** | `bot/search/` and `bot/apply/` | Platform-specific implementations of a common interface |
| **Repository** | `db/database.py` | Encapsulates all SQLite operations behind a clean API |
| **State Machine** | `bot/state.py` | Bot lifecycle: stopped → running → paused → stopped |
| **Template Method** | `BaseApplier.apply()` | Defines the skeleton, subclasses fill in the steps |
| **Pipeline** | `resume_assembler.py` | Multi-stage KB assembly: fetch → score → select → build → generate → render |
| **Observer** | SocketIO | Real-time push to all connected clients |

### Summary

You now understand the overall architecture. The system is a 6-stage pipeline (SEARCH → SCORE → FILTER → GENERATE → APPLY → TRACK). Components communicate through shared state, SocketIO, and HTTP. The design uses proven patterns for maintainability and extensibility.

### Try It

1. Trace the data flow for a single job application from search to database save
2. Identify where each design pattern appears in the project structure
3. Explain why the bot runs in a separate thread instead of the main Flask process
