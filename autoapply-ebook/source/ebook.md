---
title: "AutoApply: Build a Complete Job Application Automation Platform From Scratch"
subtitle: "A Hands-On Guide to Python, Flask, Playwright, AI, and Full-Stack Development"
author: "Moh Shahrukh Khan"
date: "2026"
---

# AutoApply: Build a Complete Job Application Automation Platform From Scratch

> **Subtitle:** A Hands-On Guide to Python, Flask, Playwright, AI, and Full-Stack Development
>
> **Author:** Moh Shahrukh Khan

**GitHub:** [github.com/mohShahrukhKhan](https://github.com/mohShahrukhKhan)

---

## Who This Book Is For

This book is for developers who want to learn full-stack Python development by building a real, working product. You should know basic Python syntax (variables, functions, loops, conditionals) but nothing more. Every other concept — web frameworks, browser automation, AI integration, databases, real-time communication, testing, desktop packaging — is taught from first principles.

If you have never built a complete application before, this book will take you from zero to a production-ready, desktop-deployable job automation platform.

## What You'll Build

By the end of this book, you will have built **AutoApply** — a complete job application automation platform that:

- **Searches** LinkedIn and Indeed for matching jobs
- **Scores** each job against your preferences (0-100)
- **Generates** tailored resumes and cover letters using AI (OpenAI, Anthropic, Google Gemini, or DeepSeek)
- **Applies** automatically on LinkedIn Easy Apply, Indeed Quick Apply, and 4 major ATS platforms (Greenhouse, Lever, Workday, Ashby)
- **Tracks** every application in a local SQLite database
- **Displays** real-time progress via a web dashboard
- **Runs** as a desktop application

All data stays on your machine. No cloud, no telemetry, no accounts.

## Prerequisites

| Requirement | Minimum Version |
|---|---|
| Python | 3.11+ |
| Node.js | 18+ (for desktop shell only) |
| Google Chrome | Latest |
| Operating System | macOS, Windows, or Linux |

No prior knowledge of Flask, Playwright, databases, or AI is required.

## How to Read This Book

This book is structured as a **sequential learning path**. Each chapter builds on the previous one. The code examples are cumulative — by the end, you will have written the entire application.

```
Part 1: Foundation → Part 2: Web Backend → Part 3: Browser Automation
    → Part 4: Platform Integration → Part 5: AI → Part 6: Bot Engine
    → Part 7: Frontend → Part 8: Desktop & Testing
```

**Do not skip chapters.** Every chapter introduces concepts that are used in later chapters.

Each technical chapter follows this pattern:

1. **Concept** — What we're building and why
2. **Code** — Working implementation with explanations
3. **Try It** — Exercises to reinforce learning
4. **Summary** — Key takeaways

## Table of Contents

### Part 1: Python Foundation
- Chapter 1: Your Development Environment
- Chapter 2: Python Essentials for This Project
- Chapter 3: Understanding the Project Architecture

### Part 2: Web Backend
- Chapter 4: Your First Flask Application
- Chapter 5: Configuration Management with Pydantic
- Chapter 6: SQLite Database Design and CRUD
- Chapter 7: Flask Blueprints and API Design
- Chapter 8: Real-Time Communication with WebSockets
- Chapter 9: Middleware — Authentication, Rate Limiting, and Security

### Part 3: Browser Automation
- Chapter 10: Introduction to Playwright
- Chapter 11: Building a Browser Manager
- Chapter 12: Anti-Detection and Session Persistence

### Part 4: Job Platform Integration
- Chapter 13: The Searcher Pattern
- Chapter 14: The Applier Pattern
- Chapter 15: LinkedIn Easy Apply
- Chapter 16: Indeed Quick Apply
- Chapter 17: ATS Platforms (Greenhouse, Lever, Workday, Ashby)

### Part 5: AI-Powered Document Generation
- Chapter 18: Multi-Provider LLM Abstraction
- Chapter 19: Prompt Engineering for Resume Generation
- Chapter 20: PDF Generation with ReportLab
- Chapter 21: Knowledge Base System
- Chapter 22: TF-IDF Resume Scorer
- Chapter 23: LaTeX Templates

### Part 6: The Bot Engine
- Chapter 24: The Main Bot Loop
- Chapter 25: State Machine and Threading
- Chapter 26: Job Scoring and Filtering Engine
- Chapter 27: Review and Login Gates

### Part 7: Frontend
- Chapter 28: Single-Page Application Architecture
- Chapter 29: Real-Time Dashboard with Socket.IO
- Chapter 30: Setup Wizard
- Chapter 31: Analytics Dashboard with Chart.js
- Chapter 32: Internationalization (i18n)

### Part 8: Desktop & Packaging
- Chapter 33: PyWebView Desktop Shell
- Chapter 34: PyInstaller Packaging

### Part 9: Testing & Quality
- Chapter 35: Testing with pytest
- Chapter 36: Security Best Practices

### Appendices
- Appendix A: Dependencies Reference
- Appendix B: Complete API Reference
- Appendix C: Database Schema Reference
- Glossary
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
# Part 3: Browser Automation

> **Goal:** Master Playwright for browser automation — launching browsers, managing sessions, and avoiding detection.

---

## Chapter 10: Introduction to Playwright

### Learning Objectives
- Understand Playwright's architecture
- Launch and configure browsers
- Navigate pages and extract data
- Handle dynamic content

### What is Playwright?

Playwright is a browser automation library developed by Microsoft. Unlike Selenium, Playwright uses the Chrome DevTools Protocol directly (no WebDriver), supports modern web features (Shadow DOM, network interception), has auto-waiting, and is faster and more reliable.

### Basic Usage

```python
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch(headless=True)
    page = browser.new_page()

    page.goto("https://www.google.com")
    page.fill("textarea[name='q']", "Playwright Python")
    page.click("input[name='btnK']")
    page.wait_for_selector("h3")

    results = page.eval_on_selector_all(
        "h3",
        "elements => elements.map(e => e.textContent)"
    )
    print(results)

    browser.close()
```

### Key Differences from Requests

| Feature | `requests` | Playwright |
|---------|-----------|------------|
| Executes JavaScript | No | Yes |
| Renders pages | No | Yes |
| Handles SPAs | No | Yes |
| Maintains session | Manually | Automatically |
| Speed | Fast | Slower (renders browser) |
| Resource usage | Low | High |

### Locators

Playwright provides powerful locator strategies:

```python
# By text
page.get_by_text("Apply Now")
page.get_by_role("button", name="Submit")

# By CSS selector
page.locator(".job-card__title")
page.locator("[data-automation-id='submit-btn']")

# By XPath
page.locator("//button[contains(text(), 'Easy Apply')]")

# Chaining
card = page.locator(".job-card").first
title = card.locator(".job-card__title").text_content()
```

### Auto-Waiting

Playwright automatically waits for elements to be ready:

```python
# These all auto-wait:
page.click("#submit-button")           # Wait for visible + stable
page.fill("#email", "user@test.com")   # Wait for input to be ready
page.wait_for_selector(".results")     # Wait for element to appear
page.wait_for_navigation()             # Wait for page load

# Manual waits
page.wait_for_timeout(1000)            # Raw wait (avoid when possible)
page.wait_for_function("window.loaded === true")
```

### Handling Dynamic Content

```python
def wait_for_content(page, selector: str, timeout: int = 10000):
    """Wait for content with proper error handling."""
    try:
        page.wait_for_selector(selector, timeout=timeout)
        page.wait_for_load_state("networkidle")
        return True
    except TimeoutError:
        return False
```

### Summary

Playwright provides reliable browser automation with auto-waiting, modern locators, and full JavaScript execution. Unlike `requests`, it handles modern SPAs.

### Try It

1. Write a script that navigates to LinkedIn, searches for "Software Engineer", and prints job titles
2. Take a screenshot of the search results
3. Extract all links from a page

---

## Chapter 11: Building a Browser Manager

### Learning Objectives
- Create a persistent browser context
- Manage browser lifecycle
- Detect system Chrome
- Handle browser errors gracefully

### Why a Browser Manager?

The bot needs a persistent browser session that survives restarts. LinkedIn and Indeed sessions should remain logged in. A `BrowserManager` class encapsulates all browser logic.

### Implementation

```python
# bot/browser.py
import logging
import subprocess
from pathlib import Path
from typing import Optional
from playwright.sync_api import sync_playwright, Browser, BrowserContext, Page

logger = logging.getLogger(__name__)

ANTI_DETECTION_ARGS = [
    "--disable-blink-features=AutomationControlled",
    "--disable-automation",
    "--no-sandbox",
    "--disable-web-security",
]

SYSTEM_CHROME_PATHS = {
    "darwin": [
        "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome",
    ],
    "win32": [
        "C:\\Program Files\\Google\\Chrome\\Application\\chrome.exe",
        "C:\\Program Files (x86)\\Google\\Chrome\\Application\\chrome.exe",
    ],
    "linux": [
        "/usr/bin/google-chrome",
        "/usr/bin/chromium-browser",
    ],
}


class BrowserManager:
    """Manages a persistent Playwright browser instance."""

    def __init__(self, data_dir: Path, headless: bool = True):
        self.data_dir = data_dir
        self.profile_dir = data_dir / "browser_profile"
        self.headless = headless
        self._playwright: Optional[sync_playwright] = None
        self._browser: Optional[Browser] = None
        self._context: Optional[BrowserContext] = None
        self._page: Optional[Page] = None

    def get_page(self) -> Page:
        """Get or create a Playwright page with persistent context."""
        if self._page is None:
            self._playwright = sync_playwright().start()

            chrome_path = self._find_system_chrome()
            if chrome_path:
                self._browser = self._playwright.chromium.launch(
                    executable_path=chrome_path,
                    headless=self.headless,
                    args=ANTI_DETECTION_ARGS,
                )
            else:
                self._browser = self._playwright.chromium.launch(
                    headless=self.headless,
                    args=ANTI_DETECTION_ARGS,
                )

            self._context = self._browser.new_context(
                storage_state=self._load_storage_state(),
                viewport={"width": 1280, "height": 800},
                user_agent=self._get_user_agent(),
            )

            self._page = self._context.new_page()
            self._page.set_default_timeout(30000)

        return self._page

    def _find_system_chrome(self) -> Optional[str]:
        import sys
        for path in SYSTEM_CHROME_PATHS.get(sys.platform, []):
            if Path(path).exists():
                return path
        return None

    def _load_storage_state(self) -> Optional[dict]:
        state_file = self.profile_dir / "storage_state.json"
        if state_file.exists():
            import json
            return json.loads(state_file.read_text())
        return None

    def _save_storage_state(self) -> None:
        if self._context:
            import json
            state = self._context.storage_state()
            state_file = self.profile_dir / "storage_state.json"
            state_file.write_text(json.dumps(state))

    def _get_user_agent(self) -> str:
        return (
            "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) "
            "AppleWebKit/537.36 (KHTML, like Gecko) "
            "Chrome/120.0.0.0 Safari/537.36"
        )

    def close(self) -> None:
        self._save_storage_state()
        if self._page:
            self._page.close()
        if self._context:
            self._context.close()
        if self._browser:
            self._browser.close()
        if self._playwright:
            self._playwright.stop()
        self._page = None
        self._context = None
        self._browser = None
        self._playwright = None
```

### Login Browser

For manual LinkedIn/Indeed login:

```python
def open_login_browser(profile_dir: Path) -> Optional[subprocess.Popen]:
    """Open system Chrome with the bot's profile for manual login."""
    import sys

    for chrome in SYSTEM_CHROME_PATHS.get(sys.platform, []):
        if Path(chrome).exists():
            return subprocess.Popen([
                chrome,
                f"--user-data-dir={profile_dir}",
                "--no-first-run",
                "https://www.linkedin.com/login",
            ])
    return None
```

### Summary

The BrowserManager creates a persistent Playwright context with session persistence, anti-detection, and system Chrome support.

### Try It

1. Add a method to clear cookies for a specific domain
2. Implement proxy configuration in BrowserManager
3. Add a `restart()` method that cleanly reopens the browser

---

## Chapter 12: Anti-Detection and Session Persistence

### Learning Objectives
- Understand browser fingerprinting
- Implement human-like behavior
- Persist sessions across restarts
- Handle CAPTCHAs

### Why Anti-Detection?

LinkedIn and other platforms block automated browsers by detecting `navigator.webdriver`, missing user gestures, unnatural typing patterns, and browser fingerprint inconsistencies.

### Disabling Automation Flags

```python
ANTI_DETECTION_SCRIPT = """
Object.defineProperty(navigator, 'webdriver', {
    get: () => undefined
});
Object.defineProperty(navigator, 'plugins', {
    get: () => [1, 2, 3, 4, 5]
});
Object.defineProperty(navigator, 'languages', {
    get: () => ['en-US', 'en']
});
window.chrome = { runtime: {} };
"""

def apply_anti_detection(page):
    page.add_init_script(ANTI_DETECTION_SCRIPT)
```

### Human-Like Behavior

```python
import random
import time


def human_type(page, selector: str, text: str):
    """Type text with human-like delays between characters."""
    page.click(selector)
    time.sleep(random.uniform(0.1, 0.3))
    for char in text:
        page.keyboard.type(char)
        time.sleep(random.uniform(0.05, 0.15))
    time.sleep(random.uniform(0.2, 0.5))


def random_pause(min_sec: float = 1.0, max_sec: float = 3.0):
    time.sleep(random.uniform(min_sec, max_sec))


def human_scroll(page):
    for _ in range(random.randint(1, 3)):
        page.evaluate(f"window.scrollBy(0, {random.randint(100, 300)})")
        time.sleep(random.uniform(0.3, 0.8))
```

### Session Persistence

```python
def check_login_session(page) -> dict[str, bool]:
    """Check if we're logged into supported platforms."""
    sessions = {}
    if "linkedin.com" in page.url:
        li_at = page.evaluate(
            "document.cookie.split('; ').find(c => c.startsWith('li_at='))"
        )
        sessions["linkedin"] = li_at is not None
    if "indeed.com" in page.url:
        csrf = page.evaluate(
            "document.cookie.split('; ').find(c => c.startsWith('INDEED_CSRF_TOKEN='))"
        )
        sessions["indeed"] = csrf is not None
    return sessions
```

### CAPTCHA Handling

```python
def detect_captcha(page) -> bool:
    """Detect common CAPTCHA patterns."""
    indicators = [
        "iframe[src*='recaptcha']",
        "iframe[src*='hcaptcha']",
        "#captcha",
        "div[class*='captcha']",
    ]
    for selector in indicators:
        try:
            if page.locator(selector).first.is_visible(timeout=1000):
                return True
        except Exception:
            continue
    return False


def handle_captcha(page) -> bool:
    """Wait for user to solve CAPTCHA."""
    logger.warning("CAPTCHA detected! User must solve manually.")
    try:
        page.wait_for_selector(
            "iframe[src*='recaptcha']",
            state="detached",
            timeout=120000
        )
        return True
    except TimeoutError:
        return False
```

### Safe Navigation

```python
def safe_goto(page, url: str, timeout: int = 30000) -> bool:
    try:
        page.goto(url, timeout=timeout, wait_until="domcontentloaded")
        return True
    except Exception as e:
        logger.error(f"Navigation failed: {e}")
        return False


def wait_for_navigation(page, timeout: int = 10000) -> bool:
    try:
        page.wait_for_load_state("networkidle", timeout=timeout)
        return True
    except Exception:
        return False
```

### Summary

Anti-detection involves multiple layers: disabling automation flags, mimicking human behavior, persisting sessions, and handling CAPTCHAs gracefully.

### Try It

1. Add mouse movement simulation (random curves between clicks)
2. Vary the viewport size randomly
3. Add tab switching behavior
# Part 4: Job Platform Integration

> **Goal:** Build the abstraction layers for searching and applying to jobs across multiple platforms.

---

## Chapter 13: The Searcher Pattern

### Learning Objectives
- Design a platform-agnostic search interface
- Implement LinkedIn job search
- Implement Indeed job search
- Handle pagination

### Base Searcher

```python
# bot/search/base.py
from abc import ABC, abstractmethod
from dataclasses import dataclass
from typing import Iterator


@dataclass
class RawJob:
    title: str
    company: str
    location: str
    salary: str
    description: str
    apply_url: str
    platform: str
    external_id: str
    posted_at: str


class BaseSearcher(ABC):
    """Abstract base for job search implementations."""

    def __init__(self, page):
        self.page = page

    @abstractmethod
    def search(self, criteria, page_number: int = 0) -> Iterator[RawJob]:
        ...
```

**Why an ABC?** The Strategy pattern lets us add new platforms by implementing `BaseSearcher`. The bot loop doesn't care which platform — it just calls `search()`.

### LinkedIn Searcher

```python
# bot/search/linkedin.py
import re
import urllib.parse
from typing import Iterator
from bot.search.base import BaseSearcher, RawJob

LINKEDIN_SEARCH_URL = (
    "https://www.linkedin.com/jobs/search/?"
    "keywords={keywords}&location={location}&"
    "f_AL=true&start={start}"
)


class LinkedInSearcher(BaseSearcher):

    def search(self, criteria, page_number: int = 0) -> Iterator[RawJob]:
        for title in criteria.job_titles:
            for location in criteria.locations:
                yield from self._search_title_location(title, location, criteria, page_number)

    def _search_title_location(self, title: str, location: str, criteria, start: int) -> Iterator[RawJob]:
        url = LINKEDIN_SEARCH_URL.format(
            keywords=urllib.parse.quote(title),
            location=urllib.parse.quote(location),
            start=start,
        )

        if not self._safe_goto(url):
            return

        cards = self.page.locator(".job-card-container")
        count = cards.count()

        for i in range(count):
            card = cards.nth(i)
            job = self._extract_job(card)
            if job:
                yield job

        if count >= 25:
            yield from self._search_title_location(title, location, criteria, start + 25)

    def _extract_job(self, card):
        try:
            card.click()
            self.page.wait_for_timeout(1000)

            title = self._get_text(".job-card-list__title")
            company = self._get_text(".job-card-container__company-name")
            location = self._get_text(".job-card-container__metadata-wrapper")
            salary = self._get_text(".job-card-container__salary-info")
            description = self._get_text(".jobs-search__job-details--wrapper")
            external_id = self._extract_job_id()

            if not title or not external_id:
                return None

            return RawJob(
                title=title.strip(),
                company=company.strip(),
                location=location.strip(),
                salary=salary.strip(),
                description=description.strip(),
                apply_url=f"https://www.linkedin.com/jobs/view/{external_id}/",
                platform="linkedin",
                external_id=external_id,
                posted_at="",
            )
        except Exception as e:
            logger.warning(f"Failed to extract job card: {e}")
            return None

    def _get_text(self, selector: str) -> str:
        try:
            return self.page.locator(selector).first.text_content() or ""
        except Exception:
            return ""

    def _extract_job_id(self) -> str:
        match = re.search(r'/jobs/view/(\d+)', self.page.url)
        return match.group(1) if match else ""

    def _safe_goto(self, url: str) -> bool:
        try:
            self.page.goto(url, timeout=30000, wait_until="domcontentloaded")
            self.page.wait_for_timeout(2000)
            return True
        except Exception:
            return False
```

### Indeed Searcher

```python
# bot/search/indeed.py
import urllib.parse
from typing import Iterator
from bot.search.base import BaseSearcher, RawJob

INDEED_SEARCH_URL = "https://www.indeed.com/jobs?q={keywords}&l={location}&start={start}"


class IndeedSearcher(BaseSearcher):

    def search(self, criteria, page_number: int = 0) -> Iterator[RawJob]:
        for title in criteria.job_titles:
            for location in criteria.locations:
                yield from self._search_page(title, location, page_number)

    def _search_page(self, title: str, location: str, start: int = 0) -> Iterator[RawJob]:
        url = INDEED_SEARCH_URL.format(
            keywords=urllib.parse.quote(title),
            location=urllib.parse.quote(location),
            start=start,
        )
        if not self._safe_goto(url):
            return

        cards = self.page.locator(".job_seen_beacon")
        for i in range(cards.count()):
            card = cards.nth(i)
            job = self._extract_job(card)
            if job:
                yield job

        if cards.count() >= 15:
            yield from self._search_page(title, location, start + 10)

    def _extract_job(self, card):
        try:
            title = card.locator(".jobTitle").first.get_attribute("title")
            company = card.locator(".companyName").text_content()
            location = card.locator(".companyLocation").text_content()
            salary = card.locator(".salary-snippet").text_content()

            card.click()
            self.page.wait_for_timeout(1000)
            description = self.page.locator("#jobDescriptionText").text_content()

            external_id = self.page.url.split("jk=")[-1].split("&")[0] if "jk=" in self.page.url else ""

            return RawJob(
                title=(title or "").strip(),
                company=(company or "").strip(),
                location=(location or "").strip(),
                salary=(salary or "").strip(),
                description=(description or "").strip(),
                apply_url=self.page.url,
                platform="indeed",
                external_id=external_id,
                posted_at="",
            )
        except Exception:
            return None
```

### Summary

The Strategy pattern through `BaseSearcher` lets the bot treat all platforms uniformly. Each implementation handles its own selectors and pagination.

### Try It

1. Add a `max_results` parameter that limits total jobs
2. Implement a Glassdoor searcher
3. Add error rate tracking — if a platform fails 5 times, skip it

---

## Chapter 14: The Applier Pattern

### Learning Objectives
- Design a platform-agnostic apply interface
- Handle multi-step forms
- Implement retry logic
- Detect errors and login walls

### Base Applier

```python
# bot/apply/base.py
from abc import ABC, abstractmethod
from dataclasses import dataclass
from pathlib import Path
import random
import time


@dataclass
class ApplyResult:
    success: bool
    message: str = ""
    login_required: bool = False
    error_type: str = ""


class BaseApplier(ABC):
    """Abstract base for job application implementations."""

    def __init__(self, page):
        self.page = page

    def apply(self, job, resume_path: Path, cover_letter_path: Path) -> ApplyResult:
        for attempt in range(2):
            try:
                result = self._do_apply(job, resume_path, cover_letter_path)
                if result.success or result.login_required:
                    return result
                time.sleep(2)
            except Exception as e:
                if attempt == 0:
                    time.sleep(2)
                    continue
                return ApplyResult(False, str(e), error_type="unknown")
        return ApplyResult(False, "Max retries exceeded")

    @abstractmethod
    def _do_apply(self, job, resume_path: Path, cover_letter_path: Path) -> ApplyResult:
        ...

    def _human_type(self, selector: str, text: str):
        self.page.click(selector)
        time.sleep(random.uniform(0.1, 0.3))
        for char in text:
            self.page.keyboard.type(char)
            time.sleep(random.uniform(0.03, 0.08))

    def _random_pause(self, min_s: float = 0.5, max_s: float = 2.0):
        time.sleep(random.uniform(min_s, max_s))

    def _safe_fill(self, selector: str, value: str):
        try:
            locator = self.page.locator(selector)
            if locator.is_visible(timeout=3000):
                locator.fill(value)
        except Exception:
            pass

    def _safe_upload(self, selector: str, file_path: Path):
        try:
            locator = self.page.locator(selector)
            if locator.is_visible(timeout=3000):
                locator.set_input_files(str(file_path))
        except Exception:
            pass

    def _safe_click(self, selector: str):
        try:
            locator = self.page.locator(selector)
            if locator.is_visible(timeout=3000):
                locator.click()
                self._random_pause()
        except Exception:
            pass
```

### ATS Detection

```python
ATS_FINGERPRINTS = {
    "greenhouse": ["boards.greenhouse.io"],
    "lever": ["jobs.lever.co"],
    "workday": ["myworkdayjobs.com"],
    "ashby": ["jobs.ashbyhq.com"],
    "linkedin": ["linkedin.com/jobs"],
    "indeed": ["indeed.com/viewjob"],
}


def detect_ats(url: str) -> str:
    from urllib.parse import urlparse
    domain = urlparse(url).netloc.lower()
    for platform, fingerprints in ATS_FINGERPRINTS.items():
        for fp in fingerprints:
            if fp in domain:
                return platform
    return "unknown"
```

### Applier Selection

```python
def get_applier(platform: str, page) -> BaseApplier:
    appliers = {
        "linkedin": LinkedInApplier,
        "indeed": IndeedApplier,
        "greenhouse": GreenhouseApplier,
        "lever": LeverApplier,
        "workday": WorkdayApplier,
        "ashby": AshbyApplier,
    }
    cls = appliers.get(platform)
    if not cls:
        raise ValueError(f"Unsupported platform: {platform}")
    return cls(page)
```

### Summary

The Applier pattern mirrors the Searcher pattern — a common base class with platform-specific implementations. Retry logic handles transient failures.

### Try It

1. Add an "unsupported" fallback that opens the URL in the user's browser
2. Implement auto-retry decorator for specific error types
3. Add form field detection that prints all visible form fields

---

## Chapter 15: LinkedIn Easy Apply

### Learning Objectives
- Navigate LinkedIn's Easy Apply modal
- Handle multi-step forms
- Upload resume and cover letter

### LinkedIn Applier

```python
# bot/apply/linkedin.py
from pathlib import Path
from bot.apply.base import BaseApplier, ApplyResult


class LinkedInApplier(BaseApplier):

    def _do_apply(self, job, resume_path: Path, cover_letter_path: Path) -> ApplyResult:
        self.page.goto(job.apply_url, wait_until="domcontentloaded")
        self._random_pause(2, 4)

        if not self._click_easy_apply():
            return ApplyResult(False, "Easy Apply button not found")

        self._random_pause(1, 2)

        for step in range(10):
            if self._is_submit_button():
                self._safe_click("button[aria-label='Submit application']")
                self._random_pause(1, 2)
                return ApplyResult(True, "Applied successfully")

            if self._is_next_button():
                self._fill_current_step(resume_path, cover_letter_path)
                self._safe_click("button[aria-label='Continue to next step']")
                self._random_pause(1, 2)
                continue

            if self._is_review_button():
                self._safe_click("button[aria-label='Review your application']")
                self._random_pause(1, 2)
                continue
            break

        return ApplyResult(False, "Could not complete Easy Apply flow")

    def _click_easy_apply(self) -> bool:
        selectors = [
            "button:has-text('Easy Apply')",
            "[data-control-name='easy_apply']",
            ".jobs-apply-button--top-card button",
        ]
        for s in selectors:
            try:
                btn = self.page.locator(s).first
                if btn.is_visible(timeout=2000):
                    btn.click()
                    return True
            except Exception:
                continue
        return False

    def _fill_current_step(self, resume_path: Path, cover_letter_path: Path):
        self._safe_fill("input[type='tel']", "")
        self._safe_upload("input[type='file']", resume_path)

        cl = self.page.locator("textarea, div[contenteditable='true']")
        if cl.is_visible(timeout=1000):
            cl.fill(cover_letter_path.read_text())

        follow = self.page.locator("label:has-text('Follow') input[type='checkbox']")
        if follow.is_visible(timeout=500) and follow.is_checked():
            follow.click()

    def _is_submit_button(self) -> bool:
        try:
            return self.page.locator("button[aria-label='Submit application']").is_visible(timeout=1000)
        except Exception:
            return False

    def _is_next_button(self) -> bool:
        try:
            return self.page.locator("button[aria-label='Continue to next step']").is_visible(timeout=1000)
        except Exception:
            return False

    def _is_review_button(self) -> bool:
        try:
            return self.page.locator("button[aria-label='Review your application']").is_visible(timeout=1000)
        except Exception:
            return False
```

### Summary

LinkedIn's Easy Apply uses a multi-step modal. The bot detects which step it's on (Next, Review, Submit) and fills fields accordingly.

### Try It

1. Add support for "Additional Questions" (dropdowns, text inputs)
2. Implement years-of-experience dropdown selection
3. Handle "Application already submitted" error message

---

## Chapter 16: Indeed Quick Apply

```python
# bot/apply/indeed.py
from pathlib import Path
from bot.apply.base import BaseApplier, ApplyResult


class IndeedApplier(BaseApplier):

    def _do_apply(self, job, resume_path: Path, cover_letter_path: Path) -> ApplyResult:
        self.page.goto(job.apply_url, wait_until="domcontentloaded")
        self._random_pause(2, 3)

        if not self._click_apply_button():
            return ApplyResult(False, "Apply button not found")

        self._random_pause(1, 2)

        self._safe_fill("input[name='name']", "")
        self._safe_fill("input[name='email']", "")
        self._safe_fill("input[name='phone']", "")
        self._safe_upload("input[type='file']", resume_path)
        self._fill_additional_questions()

        self._safe_click("button[type='submit']")
        self._random_pause(2, 3)
        return ApplyResult(True, "Applied successfully")

    def _click_apply_button(self) -> bool:
        selectors = [
            "button:has-text('Apply Now')",
            ".indeed-apply-button",
            "[data-testid='applyButton']",
        ]
        for s in selectors:
            try:
                btn = self.page.locator(s).first
                if btn.is_visible(timeout=2000):
                    btn.click()
                    return True
            except Exception:
                continue
        return False

    def _fill_additional_questions(self):
        work_auth = self.page.locator("select[name*='work'], select[name*='authorization']")
        if work_auth.is_visible(timeout=500):
            work_auth.select_option("Yes")
        visa = self.page.locator("select[name*='visa'], select[name*='sponsor']")
        if visa.is_visible(timeout=500):
            visa.select_option("No")
```

---

## Chapter 17: ATS Platforms — Greenhouse, Lever, Workday, Ashby

### Greenhouse Applier

```python
# bot/apply/greenhouse.py
class GreenhouseApplier(BaseApplier):

    def _do_apply(self, job, resume_path, cover_letter_path) -> ApplyResult:
        self.page.goto(job.apply_url, wait_until="domcontentloaded")
        self._random_pause(2, 3)

        if not self._click_apply():
            return ApplyResult(False, "Apply button not found")

        self._safe_fill("#first_name", "")
        self._safe_fill("#last_name", "")
        self._safe_fill("#email", "")
        self._safe_fill("#phone", "")
        self._safe_upload("#resume", resume_path)
        self._safe_fill("#cover_letter", cover_letter_path.read_text())
        self._safe_fill("#job_application_location", "")

        submit = self.page.locator("input[type='submit']")
        if submit.is_visible(timeout=2000):
            submit.click()
            return ApplyResult(True, "Applied successfully")
        return ApplyResult(False, "Submit button not found")

    def _click_apply(self) -> bool:
        selectors = ["a:has-text('Apply')", "button:has-text('Apply')", ".apply-button"]
        for s in selectors:
            try:
                btn = self.page.locator(s).first
                if btn.is_visible(timeout=2000):
                    btn.click()
                    return True
            except Exception:
                continue
        return False
```

### Workday Applier

Workday is a React SPA with complex multi-step forms using `[data-automation-id]` attributes:

```python
# bot/apply/workday.py
class WorkdayApplier(BaseApplier):

    def _do_apply(self, job, resume_path, cover_letter_path) -> ApplyResult:
        self.page.goto(job.apply_url, wait_until="domcontentloaded")
        self._random_pause(3, 5)

        if not self._click_apply():
            return ApplyResult(False, "Workday apply button not found")

        for _ in range(15):
            self._random_pause(1, 2)

            if self._is_submit_page():
                self._submit_application()
                return ApplyResult(True, "Applied successfully")

            if self._is_login_page():
                return ApplyResult(False, "Login required", login_required=True)

            self._fill_visible_fields(resume_path, cover_letter_path)
            self._click_next()

        return ApplyResult(False, "Max steps exceeded")

    def _click_apply(self) -> bool:
        selectors = [
            "[data-automation-id='applyButton']",
            "button:has-text('Apply')",
        ]
        for s in selectors:
            try:
                btn = self.page.locator(s).first
                if btn.is_visible(timeout=2000):
                    btn.click()
                    return True
            except Exception:
                continue
        return False

    def _is_submit_page(self) -> bool:
        try:
            return self.page.locator("[data-automation-id='submitButton']").is_visible(timeout=1000)
        except Exception:
            return False

    def _is_login_page(self) -> bool:
        try:
            return self.page.locator("[data-automation-id='loginField']").is_visible(timeout=1000)
        except Exception:
            return False

    def _fill_visible_fields(self, resume_path, cover_letter_path):
        # Resume upload
        try:
            upload = self.page.locator("input[type='file']").first
            if upload.is_visible(timeout=1000):
                upload.set_input_files(str(resume_path))
        except Exception:
            pass

        # Text inputs — match by label
        for input_el in self.page.locator("input[type='text'], input:not([type])").all():
            try:
                if not input_el.is_visible(timeout=500):
                    continue
                label = self._get_label(input_el)
                value = self._get_value_for_label(label)
                if value:
                    input_el.fill(value)
            except Exception:
                continue

        # Dropdowns
        for select in self.page.locator("select").all():
            try:
                if not select.is_visible(timeout=500):
                    continue
                label = self._get_label(select)
                value = self._get_value_for_label(label)
                if value:
                    select.select_option(value)
            except Exception:
                continue

    def _get_label(self, element) -> str:
        for attr in ["aria-label", "data-automation-id", "name"]:
            val = element.get_attribute(attr)
            if val:
                return val.replace("_", " ").replace("-", " ")
        return ""

    def _get_value_for_label(self, label: str) -> str:
        l = label.lower()
        if "first" in l and "name" in l: return ""
        if "last" in l and "name" in l: return ""
        if "email" in l: return ""
        if "phone" in l: return ""
        if "city" in l: return ""
        if "state" in l: return ""
        if "linkedin" in l: return ""
        if "work authorization" in l: return "Yes"
        if "visa" in l: return "No"
        if "gender" in l or "race" in l or "ethnicity" in l: return "Prefer not to say"
        if "veteran" in l: return "I am not a protected veteran"
        if "disability" in l: return "I do not have a disability"
        return ""

    def _click_next(self):
        selectors = [
            "[data-automation-id='bottom-navigation-next-button']",
            "button:has-text('Next')",
            "button:has-text('Continue')",
        ]
        for s in selectors:
            if self._safe_click(s):
                return

    def _submit_application(self):
        selectors = [
            "[data-automation-id='submitButton']",
            "button:has-text('Submit')",
        ]
        for s in selectors:
            if self._safe_click(s):
                return
```

### Summary

ATS platforms vary from simple single-page forms (Greenhouse, Lever, Ashby) to complex multi-step React SPAs (Workday). The key pattern: detect → fill → next → repeat.

### Try It

1. Add a Taleo applier
2. Implement session tracking for ATS-specific cookies
3. Add a test mode that prints all form fields without submitting
# Part 5: AI-Powered Document Generation

> **Goal:** Integrate with LLM providers to generate tailored resumes and cover letters.

---

## Chapter 18: Multi-Provider LLM Abstraction

### Learning Objectives
- Design a provider-agnostic LLM interface
- Implement Anthropic, OpenAI, Google, and DeepSeek clients
- Handle rate limits and errors
- Validate API keys

### Provider-Agnostic Interface

```python
# core/ai_engine.py
import time
import logging
from typing import Optional

logger = logging.getLogger(__name__)


class LLMError(Exception): pass
class RateLimitError(LLMError): pass
class AuthError(LLMError): pass


def validate_api_key(provider: str, api_key: str) -> bool:
    """Validate an API key by making a minimal test request."""
    try:
        if provider == "anthropic":
            return _validate_anthropic(api_key)
        elif provider == "openai":
            return _validate_openai(api_key)
        elif provider == "google":
            return _validate_google(api_key)
        elif provider == "deepseek":
            return _validate_deepseek(api_key)
        return False
    except Exception as e:
        logger.warning(f"API key validation failed: {e}")
        return False


def invoke_llm(prompt: str, config) -> str:
    """Call the configured LLM with retry and exponential backoff."""
    provider = config.provider
    api_key = config.api_key
    model = config.model or _default_model(provider)
    last_error = None

    for attempt in range(3):
        try:
            return _call_llm(provider, api_key, model, prompt)
        except RateLimitError as e:
            wait = 2 ** attempt
            logger.warning(f"Rate limited, retrying in {wait}s")
            time.sleep(wait)
            last_error = e
        except AuthError:
            raise
        except Exception as e:
            if attempt == 2:
                raise
            wait = 2 ** attempt
            logger.warning(f"LLM call failed, retrying: {e}")
            time.sleep(wait)
            last_error = e

    raise LLMError(f"LLM call failed after 3 retries: {last_error}")


def _call_llm(provider: str, api_key: str, model: str, prompt: str) -> str:
    if provider == "anthropic":
        return _call_anthropic(api_key, model, prompt)
    elif provider == "openai":
        return _call_openai_compatible(api_key, model, prompt)
    elif provider == "google":
        return _call_google(api_key, model, prompt)
    elif provider == "deepseek":
        return _call_openai_compatible(
            api_key, model, prompt,
            base_url="https://api.deepseek.com/v1"
        )
    raise ValueError(f"Unsupported provider: {provider}")


def _default_model(provider: str) -> str:
    return {
        "anthropic": "claude-sonnet-4-20250514",
        "openai": "gpt-4o",
        "google": "gemini-2.0-flash",
        "deepseek": "deepseek-chat",
    }.get(provider, "")
```

### Provider Implementations

```python
import requests


def _call_anthropic(api_key: str, model: str, prompt: str) -> str:
    resp = requests.post(
        "https://api.anthropic.com/v1/messages",
        headers={
            "x-api-key": api_key,
            "anthropic-version": "2023-06-01",
            "content-type": "application/json",
        },
        json={
            "model": model,
            "max_tokens": 4096,
            "messages": [{"role": "user", "content": prompt}],
        },
        timeout=60,
    )
    if resp.status_code == 401:
        raise AuthError("Invalid Anthropic API key")
    if resp.status_code == 429:
        raise RateLimitError("Anthropic rate limit exceeded")
    resp.raise_for_status()
    return resp.json()["content"][0]["text"]


def _call_openai_compatible(api_key: str, model: str, prompt: str,
                             base_url: str = "https://api.openai.com/v1") -> str:
    resp = requests.post(
        f"{base_url}/chat/completions",
        headers={"Authorization": f"Bearer {api_key}", "Content-Type": "application/json"},
        json={
            "model": model,
            "messages": [{"role": "user", "content": prompt}],
            "max_tokens": 4096,
        },
        timeout=60,
    )
    if resp.status_code == 401:
        raise AuthError("Invalid API key")
    if resp.status_code == 429:
        raise RateLimitError("Rate limit exceeded")
    resp.raise_for_status()
    return resp.json()["choices"][0]["message"]["content"]


def _call_google(api_key: str, model: str, prompt: str) -> str:
    resp = requests.post(
        f"https://generativelanguage.googleapis.com/v1beta/models/"
        f"{model}:generateContent?key={api_key}",
        headers={"Content-Type": "application/json"},
        json={
            "contents": [{"parts": [{"text": prompt}]}],
            "generationConfig": {"maxOutputTokens": 4096},
        },
        timeout=60,
    )
    if resp.status_code == 403:
        raise AuthError("Invalid Google API key")
    if resp.status_code == 429:
        raise RateLimitError("Google rate limit exceeded")
    resp.raise_for_status()
    return resp.json()["candidates"][0]["content"]["parts"][0]["text"]
```

### API Key Validation

```python
def _validate_anthropic(api_key: str) -> bool:
    resp = requests.get(
        "https://api.anthropic.com/v1/models",
        headers={"x-api-key": api_key, "anthropic-version": "2023-06-01"},
        timeout=10,
    )
    return resp.status_code == 200


def _validate_openai(api_key: str) -> bool:
    resp = requests.get(
        "https://api.openai.com/v1/models",
        headers={"Authorization": f"Bearer {api_key}"},
        timeout=10,
    )
    return resp.status_code == 200


def _validate_google(api_key: str) -> bool:
    resp = requests.get(
        "https://generativelanguage.googleapis.com/v1beta/models?key={api_key}",
        timeout=10,
    )
    return resp.status_code == 200


def _validate_deepseek(api_key: str) -> bool:
    resp = requests.get(
        "https://api.deepseek.com/v1/models",
        headers={"Authorization": f"Bearer {api_key}"},
        timeout=10,
    )
    return resp.status_code == 200
```

### Summary

The LLM abstraction provides a unified interface to multiple AI providers. Each provider implementation handles its own API format. Retry logic with exponential backoff handles transient failures.

### Try It

1. Add a new provider (Groq, Together.ai)
2. Implement streaming responses
3. Add a token usage counter

---

## Chapter 19: Prompt Engineering for Resume Generation

### Learning Objectives
- Design effective LLM prompts
- Structure prompts for ATS-optimized output
- Build context from experience files

### Resume Generation Prompt

```python
RESUME_PROMPT = """You are an expert ATS-optimized resume writer.

## Instructions
1. Use ONLY the experience information provided below. Do not fabricate.
2. Format for ATS parsing: clean structure, standard headings, no tables.
3. Tailor content to the target job description — use relevant keywords.
4. Use strong action verbs and quantify achievements.
5. Keep bullet points to 1-2 lines.

## Output Format

# Full Name
Email: | Phone: | LinkedIn:

## Professional Summary
2-3 sentences tailored to the target role.

## Experience

### Company Name | Location
*Job Title* | Start - End
- Achievement using [technologies] to accomplish [outcome]

## Education

### Degree
University | Year

## Skills
Skill 1, Skill 2, ...

---

## Candidate Experience

{experience_text}

---

## Target Job Description

{job_description}

---

Generate the resume now. Start with the name, no preamble."""


def generate_resume(experience_text: str, job_description: str, llm_config) -> str:
    prompt = RESUME_PROMPT.format(
        experience_text=experience_text,
        job_description=job_description,
    )
    return invoke_llm(prompt, llm_config)
```

### Cover Letter Prompt

```python
COVER_LETTER_PROMPT = """You are a professional cover letter writer.

## Instructions
1. Three paragraphs maximum.
2. First: Introduce yourself and state the position.
3. Second: Highlight 2-3 relevant achievements.
4. Third: Express enthusiasm and call to action.
5. Be specific — no generic templates.

## Candidate
{full_name}

## Target Job
Title: {job_title}
Company: {company}
Description: {job_description}

---

Generate the cover letter now. Start with "Dear Hiring Manager","""


def generate_cover_letter(profile, job_title: str, company: str,
                           job_description: str, llm_config) -> str:
    prompt = COVER_LETTER_PROMPT.format(
        full_name=profile.full_name,
        job_title=job_title,
        company=company,
        job_description=job_description,
    )
    return invoke_llm(prompt, llm_config)
```

### Full Document Generation Pipeline

```python
def generate_documents(job, profile, experiences_dir, output_dirs, llm_config):
    """Full pipeline: read experience → generate resume → render PDF → generate CL."""
    experience_text = read_all_experience_files(experiences_dir)

    resume_md = generate_resume(experience_text, job.description, llm_config)

    import uuid
    job_id = str(uuid.uuid4())[:8]
    md_path = output_dirs["resumes"] / f"resume_{job_id}.md"
    md_path.write_text(resume_md)

    pdf_path = md_path.with_suffix(".pdf")
    render_resume_to_pdf(resume_md, str(pdf_path))

    cl_text = generate_cover_letter(profile, job.title, job.company,
                                     job.description, llm_config)
    cl_path = output_dirs["cover_letters"] / f"cover_letter_{job_id}.txt"
    cl_path.write_text(cl_text)

    return pdf_path, md_path, cl_path, cl_text


def read_all_experience_files(experiences_dir: Path) -> str:
    parts = []
    for path in sorted(experiences_dir.glob("*.txt")):
        if path.name == "README.txt":
            continue
        parts.append(f"## {path.stem}\n{path.read_text()}")
    return "\n\n".join(parts)
```

### Summary

The prompts produce ATS-optimized output. Experience files are the source of truth — the LLM tailors them to each job description.

### Try It

1. Add resume style options (traditional, modern, creative)
2. Implement skills extraction prompt returning structured JSON
3. Add a "keywords to include" parameter

---

## Chapter 20: PDF Generation with ReportLab

### Learning Objectives
- Generate PDFs from Markdown
- Create ATS-friendly PDF layouts
- Handle different content types

### Why ReportLab?

ReportLab generates PDFs programmatically with no external dependencies. The output is ATS-safe (standard fonts, clean text layer).

### Resume Renderer

```python
# core/resume_renderer.py
from reportlab.lib.pagesizes import letter
from reportlab.lib.units import inch
from reportlab.lib.styles import ParagraphStyle
from reportlab.platypus import SimpleDocTemplate, Paragraph, Spacer, ListFlowable, ListItem
from reportlab.lib.enums import TA_CENTER
from reportlab.lib import colors
import re


def render_resume_to_pdf(md_text: str, pdf_path: str):
    doc = SimpleDocTemplate(
        pdf_path, pagesize=letter,
        leftMargin=0.47*inch, rightMargin=0.47*inch,
        topMargin=0.5*inch, bottomMargin=0.5*inch,
    )

    styles = _create_styles()
    story = []
    lines = md_text.split("\n")
    i = 0

    while i < len(lines):
        line = lines[i]
        if not line.strip():
            i += 1
            continue

        if line.startswith("# ") and not line.startswith("## "):
            story.append(Paragraph(line[2:].strip(), styles["Name"]))
            i += 1
            continue

        if line.startswith("## "):
            story.append(Spacer(1, 12))
            story.append(Paragraph(line[3:].strip(), styles["SectionHeader"]))
            story.append(Spacer(1, 4))
            i += 1
            continue

        if line.startswith("### "):
            story.append(Paragraph(line[4:].strip(), styles["SubHeader"]))
            i += 1
            continue

        if re.match(r'^(Email|Phone|LinkedIn):', line.strip()):
            story.append(Paragraph(line.strip(), styles["ContactInfo"]))
            i += 1
            continue

        if line.strip().startswith("- ") or line.strip().startswith("* "):
            bullets = []
            while i < len(lines) and (
                lines[i].strip().startswith("- ") or lines[i].strip().startswith("* ")
            ):
                text = lines[i].strip()[2:]
                bullets.append(Paragraph(_format_inline(text), styles["Bullet"]))
                i += 1
            items = [ListItem(b) for b in bullets]
            story.append(ListFlowable(items, bulletType="bullet", bulletFontSize=6, leftIndent=20))
            continue

        story.append(Paragraph(_format_inline(line.strip()), styles["Normal"]))
        i += 1

    doc.build(story)


def _create_styles():
    return {
        "Name": ParagraphStyle("Name", fontName="Helvetica-Bold", fontSize=22,
                                alignment=TA_CENTER, spaceAfter=4),
        "ContactInfo": ParagraphStyle("ContactInfo", fontName="Helvetica", fontSize=9.5,
                                       alignment=TA_CENTER, spaceAfter=8),
        "SectionHeader": ParagraphStyle("SectionHeader", fontName="Helvetica-Bold", fontSize=11,
                                         spaceBefore=6, spaceAfter=4,
                                         borderWidth=1, borderColor=colors.black, borderPadding=2),
        "SubHeader": ParagraphStyle("SubHeader", fontName="Helvetica-Bold", fontSize=10,
                                     spaceBefore=4, spaceAfter=2),
        "Bullet": ParagraphStyle("Bullet", fontName="Helvetica", fontSize=9.5,
                                  leftIndent=20, spaceBefore=1, spaceAfter=1, leading=13),
        "Normal": ParagraphStyle("Normal", fontName="Helvetica", fontSize=9.5,
                                  spaceBefore=2, spaceAfter=2, leading=13),
    }


def _format_inline(text: str) -> str:
    text = re.sub(r'\*\*(.+?)\*\*', r'<b>\1</b>', text)
    text = re.sub(r'\*(.+?)\*', r'<i>\1</i>', text)
    text = text.replace("&", "&amp;").replace("<", "&lt;").replace(">", "&gt;")
    text = re.sub(r'&lt;b&gt;(.+?)&lt;/b&gt;', r'<b>\1</b>', text)
    text = re.sub(r'&lt;i&gt;(.+?)&lt;/i&gt;', r'<i>\1</i>', text)
    return text
```

### Summary

ReportLab generates ATS-safe PDFs. The renderer handles Markdown headings, bullets, bold, and italic.

### Try It

1. Add horizontal rule support
2. Implement two-column layout for skills
3. Add page number footers

---

## Chapter 21: Knowledge Base System

### Learning Objectives
- Build a structured experience repository
- Extract entries using LLM
- Implement deduplication
- Track entry effectiveness

### The Knowledge Base Concept

The KB stores individual experience entries (skills, projects, roles) that can be assembled into tailored resumes. Unlike experience files, KB entries are granular and reusable.

```python
# core/knowledge_base.py
import json
import logging
from pathlib import Path

VALID_CATEGORIES = ["summary", "experience", "skills", "education", "projects", "certifications"]


class KnowledgeBase:

    def __init__(self, db):
        self.db = db

    def process_upload(self, file_path: Path, llm_config) -> int:
        from core.document_parser import extract_text

        text = extract_text(file_path)
        doc_id = self.db.execute(
            "INSERT INTO uploaded_documents (filename, path, raw_text) VALUES (?, ?, ?)",
            (file_path.name, str(file_path), text)
        ).lastrowid

        entries = self._extract_via_llm(text, llm_config)
        self._insert_entries(entries, doc_id)
        return doc_id

    def _extract_via_llm(self, text: str, llm_config) -> list[dict]:
        from core.ai_engine import invoke_llm

        prompt = f"""Extract professional experience entries from the document.
Output a JSON array with fields: category, text, subsection, job_title, company,
start_date, end_date, location, job_types, tags.

Valid categories: {VALID_CATEGORIES}

Document:
{text[:8000]}

Return ONLY the JSON array."""

        result = invoke_llm(prompt, llm_config)
        import re
        match = re.search(r'\[.*\]', result, re.DOTALL)
        if match:
            return json.loads(match.group())
        return []

    def _insert_entries(self, entries: list[dict], doc_id: int):
        for entry in entries:
            category = entry.get("category", "").lower()
            if category not in VALID_CATEGORIES:
                continue
            text = entry.get("text", "").strip()
            if not text:
                continue

            existing = self.db.fetchone(
                "SELECT id FROM knowledge_base WHERE text = ? AND is_active = 1",
                (text,)
            )
            if existing:
                continue

            self.db.execute(
                """INSERT INTO knowledge_base (category, text, subsection, job_types, tags, source_doc_id)
                   VALUES (?, ?, ?, ?, ?, ?)""",
                (category, text, entry.get("subsection", ""),
                 entry.get("job_types", ""), entry.get("tags", ""), doc_id)
            )

    def get_all_entries(self, category=None) -> list[dict]:
        if category:
            rows = self.db.fetchall(
                "SELECT * FROM knowledge_base WHERE category = ? AND is_active = 1",
                (category,)
            )
        else:
            rows = self.db.fetchall(
                "SELECT * FROM knowledge_base WHERE is_active = 1 ORDER BY category"
            )
        return [dict(r) for r in rows]
```

### Summary

The KB transforms unstructured documents into structured, reusable entries. LLM extraction parses uploads. Deduplication prevents redundant storage.

### Try It

1. Add keyword search across KB entries
2. Implement bulk import from ZIP
3. Add effectiveness score tracking

---

## Chapter 22: TF-IDF Resume Scorer

### Learning Objectives
- Implement TF-IDF from scratch
- Score KB entries against job descriptions
- Boost scores for matching keywords

### Why TF-IDF?

TF-IDF measures how relevant a document is to a query. Pure Python, no dependencies.

### Implementation

```python
# core/resume_scorer.py
import math
import re
from collections import Counter


def score_kb_entries(jd_text: str, entries: list[dict], config) -> list[dict]:
    if not entries or not jd_text:
        return []

    jd_tokens = _tokenize(jd_text)
    entry_tokens = [_tokenize(e["text"]) for e in entries]

    all_docs = entry_tokens + [jd_tokens]
    vocabulary = set()
    for doc in all_docs:
        vocabulary.update(doc)

    entry_tf = [_term_frequency(t, vocabulary) for t in entry_tokens]
    jd_tf = _term_frequency(jd_tokens, vocabulary)
    idf = _inverse_document_frequency(entry_tokens, vocabulary)

    jd_vector = _tfidf_vector(jd_tf, idf, vocabulary)
    entry_vectors = [_tfidf_vector(tf, idf, vocabulary) for tf in entry_tf]

    scored = []
    for i, entry in enumerate(entries):
        similarity = _cosine_similarity(jd_vector, entry_vectors[i])
        keyword_boost = _compute_keyword_boost(jd_text, entry["text"])
        final_score = similarity + keyword_boost
        scored.append({**entry, "score": round(min(final_score, 1.0), 4)})

    min_score = config.get("min_score", 0.60)
    scored = [s for s in scored if s["score"] >= min_score]
    scored.sort(key=lambda x: x["score"], reverse=True)
    return scored


def _tokenize(text: str) -> list[str]:
    text = text.lower()
    text = re.sub(r'[^a-z0-9\s+]', ' ', text)
    tokens = text.split()
    stopwords = {'the', 'a', 'an', 'and', 'or', 'but', 'in', 'on', 'at', 'to',
                 'for', 'of', 'with', 'by', 'is', 'was', 'are', 'were', 'be',
                 'been', 'being', 'have', 'has', 'had', 'do', 'does', 'did',
                 'will', 'would', 'could', 'should', 'may', 'might', 'shall',
                 'can', 'need', 'dare', 'ought', 'used'}
    return [t for t in tokens if t not in stopwords]


def _term_frequency(tokens: list[str], vocabulary: set) -> dict[str, float]:
    freq = Counter(tokens)
    max_freq = max(freq.values()) if freq else 1
    return {word: freq.get(word, 0) / max_freq for word in vocabulary}


def _inverse_document_frequency(docs: list[list[str]], vocabulary: set) -> dict[str, float]:
    n = len(docs)
    idf = {}
    for word in vocabulary:
        df = sum(1 for doc in docs if word in doc)
        idf[word] = math.log((n + 1) / (df + 1)) + 1
    return idf


def _tfidf_vector(tf: dict, idf: dict, vocabulary: set) -> list[float]:
    return [tf[word] * idf[word] for word in sorted(vocabulary)]


def _cosine_similarity(v1: list[float], v2: list[float]) -> float:
    dot = sum(a * b for a, b in zip(v1, v2))
    norm1 = math.sqrt(sum(a * a for a in v1))
    norm2 = math.sqrt(sum(b * b for b in v2))
    if norm1 == 0 or norm2 == 0:
        return 0.0
    return dot / (norm1 * norm2)
```

### Summary

TF-IDF measures entry relevance to each job description. The scorer returns entries sorted by match quality.

### Try It

1. Add bi-gram support (pairs of words)
2. Implement a synonym expander
3. Add position bias (recent experience weighted higher)

---

## Chapter 23: LaTeX Templates

### Learning Objectives
- Create LaTeX resume templates
- Compile LaTeX to PDF
- Handle template variables

### LaTeX Resume Template

```latex
% templates/latex/classic.tex
\documentclass[11pt]{article}
\usepackage[letterpaper,margin=0.5in]{geometry}
\usepackage{enumitem}
\usepackage{hyperref}

\newcommand{\VAR}[1]{#1}

\begin{document}

\BLOCK{for entry in entries}
\BLOCK{if entry.category == 'summary'}
\VAR{entry.text}

\BLOCK{elif entry.category == 'experience'}
\\subsection*{\VAR{entry.company}}
\\textit{\VAR{entry.job_title}} $|$ \VAR{entry.start_date} - \VAR{entry.end_date}
\\begin{itemize}[nosep,leftmargin=*]
\item \VAR{entry.text}
\\end{itemize}

\BLOCK{elif entry.category == 'skills'}
\\subsection*{Skills}
\VAR{entry.text}

\BLOCK{endif}
\BLOCK{endfor}

\end{document}
```

### LaTeX Compiler

```python
# core/latex_compiler.py
import subprocess
import logging
from pathlib import Path
from jinja2 import Environment, FileSystemLoader

logger = logging.getLogger(__name__)


def find_pdflatex() -> str:
    """Find pdflatex in the system."""
    import shutil
    path = shutil.which("pdflatex")
    if path:
        return path
    # Check common install locations
    for p in [
        "/usr/bin/pdflatex",
        "/usr/local/bin/pdflatex",
        "/Library/TeX/texbin/pdflatex",
    ]:
        if Path(p).exists():
            return p
    return ""


def render_template(name: str, context: dict) -> str:
    """Render a LaTeX template with given context."""
    template_dir = Path(__file__).parent.parent / "templates" / "latex"
    env = Environment(
        loader=FileSystemLoader(str(template_dir)),
        block_start_string="\\BLOCK{",
        block_end_string="}",
        variable_start_string="\\VAR{",
        variable_end_string="}",
    )
    template = env.get_template(f"{name}.tex")
    return template.render(**context)


def compile_latex(tex_content: str, output_dir: Path) -> Path:
    """Compile LaTeX content to PDF."""
    pdflatex = find_pdflatex()
    if not pdflatex:
        raise RuntimeError("pdflatex not found. Install TeX distribution.")

    tex_path = output_dir / "resume.tex"
    tex_path.write_text(tex_content)

    for _ in range(2):  # Two passes for cross-references
        result = subprocess.run(
            [pdflatex, "-interaction=nonstopmode", "-output-directory", str(output_dir), str(tex_path)],
            capture_output=True, text=True, timeout=30,
        )
        if result.returncode != 0:
            logger.warning(f"LaTeX compilation warning: {result.stderr[:200]}")

    pdf_path = output_dir / "resume.pdf"
    if not pdf_path.exists():
        raise RuntimeError("PDF was not generated")
    return pdf_path
```

### Summary

LaTeX provides pixel-perfect resume formatting. The Jinja2 template engine integrates with LaTeX's syntax for clean separation of content and presentation.

### Try It

1. Add a "modern" template with colored headers
2. Implement template selection from config
3. Add a PDF content cache using SHA256 hashes
# Part 6: The Bot Engine

> **Goal:** Build the main bot loop that orchestrates searching, scoring, generating, and applying.

---

## Chapter 24: The Main Bot Loop

### Learning Objectives
- Implement the search → score → generate → apply pipeline
- Coordinate multiple platform searchers
- Handle daily application limits
- Emit real-time status updates

### The Bot Loop

The bot runs in a background thread. It iterates over configured platforms, searches for jobs, scores them, generates documents, and applies.

```python
# bot/bot.py
import time
import logging
from pathlib import Path
from typing import Callable

logger = logging.getLogger(__name__)


def run_bot(state, config, db, emit_func: Callable):
    """Main bot loop. Runs until state.stop_flag is True."""
    from bot.search.linkedin import LinkedInSearcher
    from bot.search.indeed import IndeedSearcher
    from bot.browser import BrowserManager
    from core.filter import score_job, detect_ats
    from core.ai_engine import generate_documents
    from bot.apply import get_applier

    data_dir = Path.home() / ".autoapply"
    browser = BrowserManager(data_dir, headless=config.bot.apply_mode != "watch")
    page = browser.get_page()

    # Apply anti-detection
    from bot.browser import apply_anti_detection
    apply_anti_detection(page)

    searchers = []
    if "linkedin" in config.bot.enabled_platforms:
        searchers.append(LinkedInSearcher(page))
    if "indeed" in config.bot.enabled_platforms:
        searchers.append(IndeedSearcher(page))

    state.status = "running"
    state.applied_today = 0
    state.start_time = time.time()

    while not state.stop_flag:
        for searcher in searchers:
            if state.stop_flag:
                break
            for raw_job in searcher.search(config.search_criteria):
                if state.stop_flag:
                    break

                # Check daily limit
                if state.applied_today >= config.bot.max_applications_per_day:
                    emit_func("feed_event", {"type": "INFO", "message": "Daily limit reached"})
                    state.stop_flag = True
                    break

                # Score
                scored = score_job(raw_job, config, db)

                emit_func("bot_status", state.get_status_dict())
                emit_func("feed_event", {
                    "type": "FOUND",
                    "job_title": raw_job.title,
                    "company": raw_job.company,
                    "platform": raw_job.platform,
                    "score": scored.score,
                })

                if not scored.pass_filter:
                    emit_func("feed_event", {
                        "type": "FILTERED",
                        "job_title": raw_job.title,
                        "company": raw_job.company,
                        "score": scored.score,
                        "message": scored.skip_reason,
                    })
                    _save_skipped(db, raw_job, scored)
                    continue

                # Generate documents
                emit_func("feed_event", {"type": "GENERATING", "job_title": raw_job.title})
                try:
                    pdf_path, md_path, cl_path, cl_text = generate_documents(
                        raw_job, config.profile, data_dir / "profile" / "experiences",
                        {
                            "resumes": data_dir / "profile" / "resumes",
                            "cover_letters": data_dir / "profile" / "cover_letters",
                        },
                        config.llm,
                    )
                except Exception as e:
                    logger.error(f"Document generation failed: {e}")
                    emit_func("feed_event", {"type": "ERROR", "message": f"Generation failed: {e}"})
                    continue

                # Review gate
                if config.bot.apply_mode != "full_auto":
                    emit_func("feed_event", {"type": "REVIEW", "job_title": raw_job.title})
                    state.wait_for_review()
                    if state.stop_flag:
                        break

                # Apply
                platform = detect_ats(raw_job.apply_url)
                emit_func("feed_event", {"type": "APPLYING", "platform": platform})

                try:
                    applier = get_applier(platform, page)
                    result = applier.apply(raw_job, pdf_path, cl_path)

                    if result.login_required:
                        emit_func("feed_event", {"type": "LOGIN_REQUIRED", "platform": platform})
                        state.wait_for_login()
                        if state.stop_flag:
                            break
                        # Retry
                        result = applier.apply(raw_job, pdf_path, cl_path)

                    if result.success:
                        state.applied_today += 1
                        _save_application(db, raw_job, scored, pdf_path, md_path, cl_path)
                        emit_func("feed_event", {
                            "type": "APPLIED",
                            "job_title": raw_job.title,
                            "company": raw_job.company,
                        })
                    else:
                        _save_error(db, raw_job, result.message)
                        emit_func("feed_event", {"type": "ERROR", "message": result.message})

                except Exception as e:
                    logger.error(f"Apply failed: {e}")
                    _save_error(db, raw_job, str(e))
                    emit_func("feed_event", {"type": "ERROR", "message": str(e)})

                # Delay between applications
                time.sleep(config.bot.delay_seconds)

        # If no more jobs, wait and search again
        for _ in range(config.bot.search_interval_seconds // 5):
            if state.stop_flag:
                break
            time.sleep(5)

    state.status = "stopped"
    browser.close()
    emit_func("bot_status", state.get_status_dict())
```

### Helper Functions

```python
def _save_application(db, job, scored, pdf_path, md_path, cl_path):
    """Save a successful application to the database."""
    db.save_application({
        "external_id": job.external_id,
        "platform": job.platform,
        "title": job.title,
        "company": job.company,
        "location": job.location,
        "salary": job.salary,
        "url": job.apply_url,
        "match_score": scored.score,
        "status": "applied",
        "resume_path": str(pdf_path),
        "cover_letter_path": str(cl_path),
        "description_path": "",
    })


def _save_skipped(db, job, scored):
    """Save a filtered/skipped job to the database."""
    db.save_application({
        "external_id": job.external_id,
        "platform": job.platform,
        "title": job.title,
        "company": job.company,
        "location": job.location,
        "salary": job.salary,
        "url": job.apply_url,
        "match_score": scored.score,
        "status": "skipped",
    })


def _save_error(db, job, error_message):
    """Save a failed application."""
    db.save_application({
        "external_id": job.external_id,
        "platform": job.platform,
        "title": job.title,
        "company": job.company,
        "location": job.location,
        "salary": job.salary,
        "url": job.apply_url,
        "match_score": 0,
        "status": "error",
        "notes": error_message,
    })
```

### Summary

The bot loop orchestrates the entire 6-stage pipeline. It runs in a background thread and communicates with the frontend via the emit function. Daily limits and delays prevent rate limiting.

### Try It

1. Add a blacklist check before scoring
2. Implement bot pause/resume using threading.Event
3. Add a "dry run" mode that prints what it would do without actually applying

---

## Chapter 25: State Machine and Threading

### Learning Objectives
- Build a thread-safe state machine
- Implement review and login gates
- Handle race conditions with locks

### Bot State

```python
# bot/state.py
import threading
from dataclasses import dataclass, field


@dataclass
class BotState:
    status: str = "stopped"  # stopped, running, paused
    stop_flag: bool = False
    applied_today: int = 0
    errors_today: int = 0
    jobs_found_today: int = 0
    start_time: float = 0.0

    _lock: threading.Lock = field(default_factory=threading.Lock, repr=False)

    # Review gate
    review_event: threading.Event = field(default_factory=threading.Event, repr=False)
    review_decision: str = ""

    # Login gate
    login_event: threading.Event = field(default_factory=threading.Event, repr=False)
    login_decision: str = ""

    def set_review_decision(self, decision: str) -> None:
        with self._lock:
            self.review_decision = decision
        self.review_event.set()

    def wait_for_review(self, timeout: float = 300) -> str:
        self.review_event.wait(timeout)
        self.review_event.clear()
        with self._lock:
            d = self.review_decision
            self.review_decision = ""
        return d

    def set_login_decision(self, decision: str) -> None:
        with self._lock:
            self.login_decision = decision
        self.login_event.set()

    def wait_for_login(self, timeout: float = 300) -> str:
        self.login_event.wait(timeout)
        self.login_event.clear()
        with self._lock:
            d = self.login_decision
            self.login_decision = ""
        return d

    def get_status_dict(self) -> dict:
        with self._lock:
            return {
                "status": self.status,
                "applied_today": self.applied_today,
                "errors_today": self.errors_today,
                "jobs_found_today": self.jobs_found_today,
                "running_duration": time.time() - self.start_time if self.start_time else 0,
            }
```

### Bot Control Routes

```python
# routes/bot.py
from flask import Blueprint, request
from app_state import bot_state, bot_thread
from . import api_response
import threading

bot_bp = Blueprint("bot", __name__, url_prefix="/api/bot")


@bot_bp.route("/start", methods=["POST"])
def start_bot():
    if bot_state.status == "running":
        return api_response(error="Bot already running", status=409)

    from bot.bot import run_bot
    from config.settings import load_config
    from app_state import db

    config = load_config()
    bot_state.stop_flag = False
    bot_state.status = "running"

    def _make_emit(sio):
        def emit(event, data):
            try:
                sio.emit(event, data)
            except Exception:
                pass
        return emit

    from app_state import socketio as sio
    emit_func = _make_emit(sio)

    thread = threading.Thread(
        target=run_bot,
        args=(bot_state, config, db, emit_func),
        daemon=True,
    )
    thread.start()

    # Store thread reference
    from app_state import bot_thread
    bot_thread = thread

    return api_response({"status": "started"})


@bot_bp.route("/stop", methods=["POST"])
def stop_bot():
    bot_state.stop_flag = True
    return api_response({"status": "stopping"})


@bot_bp.route("/pause", methods=["POST"])
def pause_bot():
    bot_state.status = "paused"
    return api_response({"status": "paused"})


@bot_bp.route("/resume", methods=["POST"])
def resume_bot():
    bot_state.status = "running"
    return api_response({"status": "resumed"})


@bot_bp.route("/status")
def status():
    return api_response(bot_state.get_status_dict())
```

### Summary

The state machine is thread-safe and uses `threading.Event` for bot → user communication. The review and login gates let the frontend control bot execution.

### Try It

1. Add a "paused" status that stops job processing mid-search
2. Implement a cooldown state between applications
3. Add error counting — stop bot after 10 consecutive errors

---

## Chapter 26: Job Scoring and Filtering Engine

### Learning Objectives
- Score jobs on multiple dimensions
- Detect and skip duplicates
- Handle salary parsing

### The Scoring Engine

```python
# core/filter.py
from dataclasses import dataclass, field
from uuid import uuid4


@dataclass
class ScoredJob:
    id: str = field(default_factory=lambda: str(uuid4()))
    raw: "RawJob" = None
    score: float = 0.0
    pass_filter: bool = True
    skip_reason: str = ""


def score_job(raw_job, config, db) -> ScoredJob:
    """Score a job 0-100 based on title, salary, location, and keywords."""
    scored = ScoredJob(raw=raw_job)

    # Hard disqualifiers
    if _is_duplicate(db, raw_job):
        scored.skip_reason = "Duplicate"
        return scored

    if raw_job.company.lower() in [c.lower() for c in config.company_blacklist]:
        scored.skip_reason = "Blacklisted company"
        return scored

    if _has_excluded_keywords(raw_job, config.search_criteria.keywords_exclude):
        scored.skip_reason = "Excluded keywords"
        return scored

    # Scoring
    score = 0.0
    score += _title_match(raw_job.title, config.search_criteria.job_titles)     # 0-35
    score += _salary_match(raw_job.salary, config.search_criteria.salary_min)    # 0-20
    score += _location_match(raw_job.location, config.search_criteria)           # 0-20
    score += _keyword_match(raw_job.description, config.search_criteria.keywords_include)  # 0-25

    scored.score = score

    # Filter
    if score < config.bot.min_match_score:
        scored.pass_filter = False
        scored.skip_reason = f"Score {score:.0f} < {config.bot.min_match_score}"

    return scored


def _is_duplicate(db, job) -> bool:
    """Check if this job was already applied to."""
    existing = db.fetchone(
        "SELECT id FROM applications WHERE external_id = ? AND platform = ?",
        (job.external_id, job.platform)
    )
    return existing is not None


def _has_excluded_keywords(job, excluded: list[str]) -> bool:
    """Check if the job contains any excluded keywords."""
    text = f"{job.title} {job.description}".lower()
    return any(kw.lower() in text for kw in excluded)


def _title_match(title: str, target_titles: list[str]) -> float:
    """Score 0-35 for title match."""
    title_lower = title.lower()
    title_words = set(re.findall(r'\w+', title))

    for target in target_titles:
        target_lower = target.lower()
        # Exact match
        if target_lower == title_lower:
            return 35.0
        # Partial match
        target_words = set(re.findall(r'\w+', target_lower))
        overlap = len(title_words & target_words)
        if overlap > 0:
            return min(35.0, overlap * 10)

    return 0.0
```

### Salary Parsing

```python
import re


def _salary_match(salary_str: str, salary_min: float | None) -> float:
    """Score 0-20 for salary meeting minimum."""
    if not salary_min or not salary_str:
        return 10.0  # Partial score if unknown

    amount = _extract_salary_number(salary_str)
    if amount is None:
        return 10.0

    if amount >= salary_min:
        return 20.0
    elif amount >= salary_min * 0.8:
        return 10.0
    return 0.0


def _extract_salary_number(salary_str: str) -> float | None:
    """Extract a numeric salary value from a string like '$120K' or '$60/hr'."""
    s = salary_str.lower().replace(",", "")

    # $120K - $150K
    match = re.search(r'\$?(\d+)k', s)
    if match:
        return float(match.group(1)) * 1000

    # $120,000
    match = re.search(r'\$?(\d{5,})', s)
    if match:
        return float(match.group(1))

    # $60/hr
    match = re.search(r'\$?(\d+\.?\d*)\s*/?\s*hr', s)
    if match:
        return float(match.group(1)) * 2080  # Annualize

    return None
```

### Location and Keyword Matching

```python
def _location_match(location: str, criteria) -> float:
    """Score 0-20 for location match."""
    if criteria.remote_only:
        if "remote" in location.lower():
            return 20.0
        return 0.0

    loc_lower = location.lower()
    for target in criteria.locations:
        target_lower = target.lower()
        if target_lower in loc_lower or loc_lower in target_lower:
            return 20.0
    return 5.0  # Partial for non-matching location


def _keyword_match(description: str, keywords: list[str]) -> float:
    """Score 0-25 based on keyword presence."""
    if not keywords or not description:
        return 0.0

    desc_lower = description.lower()
    matches = sum(1 for kw in keywords if kw.lower() in desc_lower)
    return min(25.0, matches * 5.0)
```

### Summary

The scoring engine evaluates jobs on 4 dimensions. Hard disqualifiers (duplicates, blacklist, excluded keywords) bypass scoring entirely.

### Try It

1. Add experience level scoring (entry, mid, senior)
2. Implement company rating boost
3. Add a minimum salary floor that disqualifies below it

---

## Chapter 27: Review and Login Gates

### Learning Objectives
- Implement the review gate for manual approval
- Handle login-required scenarios
- Integrate with the frontend

### Review Gate

The review gate pauses the bot before applying. The user can approve, skip, or edit.

```python
# In the bot loop:
if config.bot.apply_mode != "full_auto":
    emit_func("feed_event", {
        "type": "REVIEW",
        "job_title": raw_job.title,
        "company": raw_job.company,
        "match_score": scored.score,
    })

    decision = state.wait_for_review(timeout=300)

    if decision == "skip" or state.stop_flag:
        _save_skipped(db, raw_job, scored)
        continue
    elif decision == "stop":
        state.stop_flag = True
        break
    # "approve" continues to apply
```

### Login Gate

When the applier detects a login wall, it signals the user:

```python
@bot_bp.route("/review", methods=["POST"])
def review_decision():
    """User has decided on a job under review."""
    data = request.get_json()
    decision = data.get("decision", "skip")  # approve, skip, stop

    bot_state.set_review_decision(decision)

    return api_response({"decision": decision})


@bot_bp.route("/login", methods=["POST"])
def login_decision():
    """User has completed manual login."""
    data = request.get_json()
    decision = data.get("decision", "done")  # done, skip

    bot_state.set_login_decision(decision)

    return api_response({"decision": decision})
```

### Review Card Frontend

```javascript
// Called when REVIEW feed_event arrives
socket.on("feed_event", (event) => {
    if (event.type === "REVIEW") {
        showReviewCard(event.job_title, event.company, event.match_score);
    }
});

function showReviewCard(title, company, score) {
    document.getElementById("review-modal").classList.remove("hidden");
    document.getElementById("review-title").textContent = title;
    document.getElementById("review-company").textContent = company;
    document.getElementById("review-score").textContent = score;
}

function approveJob() {
    apiFetch("/api/bot/review", { method: "POST", body: { decision: "approve" } });
    closeModal("review-modal");
}

function skipJob() {
    apiFetch("/api/bot/review", { method: "POST", body: { decision: "skip" } });
    closeModal("review-modal");
}

function stopBot() {
    apiFetch("/api/bot/review", { method: "POST", body: { decision: "stop" } });
    closeModal("review-modal");
}
```

### Summary

The review and login gates let the user control the bot in real-time. Threading.Event blocks the bot thread until the user responds via the HTTP API.

### Try It

1. Add a timeout for review decisions (auto-skip after 5 minutes)
2. Implement an "edit resume" option before approving
3. Add a "never apply to this company" shortcut
# Part 7: Frontend

> **Goal:** Build the single-page application dashboard with real-time updates, setup wizard, and analytics.

---

## Chapter 28: Single-Page Application Architecture

### Learning Objectives
- Structure a vanilla JS SPA
- Manage client-side state
- Implement tab navigation
- Handle API calls with auth

### Why Vanilla JS?

No framework (React, Vue, Angular) is needed. The application has a single user and moderate complexity. Vanilla JS keeps the bundle small, avoids build steps, and is easier to debug.

### HTML Shell

The entire frontend lives in a single HTML file. JavaScript modules are loaded as ES modules:

```html
<!-- templates/index.html -->
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title data-i18n="app.page_title">AutoApply — Job Application Dashboard</title>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/socket.io/4.7.4/socket.io.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.min.js"></script>
    <link rel="stylesheet" href="/static/css/main.css">
</head>
<body>
    <div id="app">
        <!-- Navigation -->
        <nav id="sidebar" role="navigation" aria-label="Main Navigation">
            <div class="nav-header">
                <h1>AutoApply</h1>
            </div>
            <ul class="nav-links">
                <li><a href="#dashboard" class="nav-item active" data-screen="dashboard">
                    <span class="nav-icon">📊</span> Dashboard
                </a></li>
                <li><a href="#applications" class="nav-item" data-screen="applications">
                    <span class="nav-icon">📋</span> Applications
                </a></li>
                <li><a href="#analytics" class="nav-item" data-screen="analytics">
                    <span class="nav-icon">📈</span> Analytics
                </a></li>
                <li><a href="#settings" class="nav-item" data-screen="settings">
                    <span class="nav-icon">⚙️</span> Settings
                </a></li>
                <li><a href="#knowledge-base" class="nav-item" data-screen="knowledge-base">
                    <span class="nav-icon">📚</span> Knowledge Base
                </a></li>
            </ul>
        </nav>

        <!-- Main Content -->
        <main id="content">
            <!-- Screen containers are populated by JS -->
            <div id="screen-dashboard" class="screen active"></div>
            <div id="screen-applications" class="screen"></div>
            <div id="screen-analytics" class="screen"></div>
            <div id="screen-settings" class="screen"></div>
            <div id="screen-knowledge-base" class="screen"></div>
        </main>
    </div>

    <!-- Setup Wizard Overlay -->
    <div id="wizard-overlay" class="overlay hidden">
        <div id="wizard-box" class="modal">
            <!-- 7-step setup wizard -->
        </div>
    </div>

    <!-- Modals -->
    <div id="review-modal" class="overlay hidden"></div>
    <div id="login-modal" class="overlay hidden"></div>

    <script type="module" src="/static/js/app.js"></script>
</body>
</html>
```

### Entry Point (app.js)

```javascript
// static/js/app.js
import { initSocket } from "./socket.js";
import { initNavTabs } from "./navigation.js";
import { initWizard } from "./wizard.js";
import { initBotControl } from "./bot-control.js";
import { loadSettings } from "./settings.js";
import { loadApplications } from "./applications.js";
import { initAnalytics } from "./analytics.js";

// Initialize all modules
document.addEventListener("DOMContentLoaded", async () => {
    // Check if setup is needed
    const setupStatus = await apiFetch("/api/config/setup/status");
    if (!setupStatus.data.complete) {
        initWizard();
    }

    initNavTabs();
    initSocket();
    initBotControl();
    loadSettings();
    loadApplications();
    initAnalytics();
});
```

### Auth Client

```javascript
// static/js/auth.js
const API_TOKEN = document.querySelector("meta[name='api-token']")?.content || "";

// Patch fetch to include auth header
const originalFetch = window.fetch;
window.fetch = function(url, options = {}) {
    options.headers = options.headers || {};
    options.headers["Authorization"] = `Bearer ${API_TOKEN}`;
    options.headers["Content-Type"] = "application/json";
    return originalFetch(url, options);
};

// Convenience wrapper
window.apiFetch = async function(url, options = {}) {
    const resp = await fetch(url, options);
    return resp.json();
};
```

### Client-Side State

```javascript
// static/js/state.js
const state = {
    botStatus: "stopped",
    appliedToday: 0,
    errorsToday: 0,
    jobsFoundToday: 0,
    aiAvailable: false,
    stats: {},
};

export function updateState(newState) {
    Object.assign(state, newState);
}

export function getState() {
    return state;
}
```

### Summary

The SPA uses a module-based architecture. Each screen is a separate JS module. The auth wrapper ensures all API calls include the Bearer token.

### Try It

1. Add a dark mode toggle
2. Implement client-side routing with hash-based navigation
3. Add keyboard shortcuts (Ctrl+1-5 for screens)

---

## Chapter 29: Real-Time Dashboard with Socket.IO

### Learning Objectives
- Connect to SocketIO server
- Handle bot status updates
- Display real-time feed events
- Update live stats

### Socket Client

```javascript
// static/js/socket.js
import { updateState } from "./state.js";

let socket;

export function initSocket() {
    socket = io({
        transports: ["websocket", "polling"],
    });

    socket.on("connect", () => {
        console.log("Connected to bot server");
    });

    socket.on("bot_status", (status) => {
        updateState(status);
        renderBotStatus(status);
        renderStats(status);
    });

    socket.on("feed_event", (event) => {
        addFeedItem(event);
        updateStatsFromEvent(event);
    });
}
```

### Bot Control UI

```javascript
// static/js/bot-control.js
export function initBotControl() {
    document.getElementById("btn-start").addEventListener("click", async () => {
        await apiFetch("/api/bot/start", { method: "POST" });
    });

    document.getElementById("btn-stop").addEventListener("click", async () => {
        await apiFetch("/api/bot/stop", { method: "POST" });
    });

    document.getElementById("btn-pause").addEventListener("click", async () => {
        await apiFetch("/api/bot/pause", { method: "POST" });
    });
}

function renderBotStatus(status) {
    const indicator = document.getElementById("bot-indicator");
    indicator.className = `status-${status.status}`;
    indicator.textContent = status.status.toUpperCase();

    document.getElementById("btn-start").disabled = status.status === "running";
    document.getElementById("btn-pause").disabled = status.status !== "running";
    document.getElementById("btn-stop").disabled = status.status === "stopped";
}

function renderStats(status) {
    document.getElementById("stat-applied").textContent = status.appliedToday;
    document.getElementById("stat-errors").textContent = status.errorsToday;
    document.getElementById("stat-found").textContent = status.jobsFoundToday;

    const duration = status.runningDuration || 0;
    const mins = Math.floor(duration / 60);
    const secs = Math.floor(duration % 60);
    document.getElementById("stat-duration").textContent = `${mins}m ${secs}s`;
}
```

### Real-Time Feed

```javascript
// static/js/feed.js
export function addFeedItem(event) {
    const feed = document.getElementById("feed-list");
    const item = document.createElement("div");
    item.className = `feed-item feed-${event.type.toLowerCase()}`;

    item.innerHTML = `
        <span class="feed-icon">${iconFor(event.type)}</span>
        <span class="feed-message">${escHtml(event.message || event.job_title)}</span>
        <span class="feed-time">${new Date().toLocaleTimeString()}</span>
    `;

    feed.prepend(item);

    // Keep max 50 items
    while (feed.children.length > 50) {
        feed.removeChild(feed.lastChild);
    }
}

function iconFor(type) {
    const icons = {
        FOUND: "🔍",
        FILTERED: "⏭️",
        GENERATING: "📝",
        APPLIED: "✅",
        ERROR: "❌",
        REVIEW: "👀",
        LOGIN_REQUIRED: "🔑",
    };
    return icons[type] || "ℹ️";
}
```

### Summary

The SocketIO client receives real-time bot updates and renders them as a live feed. The bot control buttons start, stop, and pause the bot. Stats show current session metrics.

### Try It

1. Add sound notifications for APPLIED events
2. Implement a badge counter for new events
3. Add a clear feed button

---

## Chapter 30: Setup Wizard

### Learning Objectives
- Create a multi-step wizard
- Validate each step before proceeding
- Save configuration on completion

### Wizard Steps

```javascript
// static/js/wizard.js
const STEPS = [
    { id: "welcome", title: "Welcome to AutoApply" },
    { id: "profile", title: "Your Profile" },
    { id: "search", title: "What jobs are you looking for?" },
    { id: "answers", title: "Application Answers" },
    { id: "ai", title: "AI Configuration (Optional)" },
    { id: "experience", title: "Upload Experience" },
    { id: "done", title: "You're All Set!" },
];

let currentStep = 0;

export function initWizard() {
    document.getElementById("wizard-overlay").classList.remove("hidden");
    renderStep(currentStep);
}

function renderStep(index) {
    const step = STEPS[index];
    const container = document.getElementById("wizard-content");

    container.innerHTML = wizardTemplates[step.id]();

    document.getElementById("wizard-title").textContent = step.title;
    document.getElementById("wizard-step-indicator").textContent =
        `Step ${index + 1} of ${STEPS.length}`;

    // Navigation buttons
    document.getElementById("btn-wizard-next").onclick = () => nextStep();
    document.getElementById("btn-wizard-back").onclick = () => prevStep();
    document.getElementById("btn-wizard-back").style.display = index > 0 ? "block" : "none";
}

async function nextStep() {
    // Validate current step
    if (!validateStep(currentStep)) return;

    // Save if on last step
    if (currentStep === STEPS.length - 1) {
        await saveWizardData();
        document.getElementById("wizard-overlay").classList.add("hidden");
        return;
    }

    // Save intermediate steps
    await saveCurrentStepData(currentStep);

    currentStep++;
    renderStep(currentStep);
}

function prevStep() {
    if (currentStep > 0) {
        currentStep--;
        renderStep(currentStep);
    }
}

async function saveWizardData() {
    const config = {
        profile: {
            firstName: document.getElementById("input-first-name")?.value || "",
            lastName: document.getElementById("input-last-name")?.value || "",
            email: document.getElementById("input-email")?.value || "",
            phone: document.getElementById("input-phone")?.value || "",
            city: document.getElementById("input-city")?.value || "",
            state: document.getElementById("input-state")?.value || "",
        },
        search_criteria: {
            job_titles: getTagValues("job-titles"),
            locations: getTagValues("locations"),
            keywords_include: getTagValues("keywords"),
        },
        bot: {
            min_match_score: parseInt(document.getElementById("input-min-score")?.value || "75"),
            max_applications_per_day: parseInt(document.getElementById("input-max-daily")?.value || "50"),
        },
    };

    await apiFetch("/api/config/", {
        method: "PUT",
        body: JSON.stringify(config),
    });
}
```

### Summary

The setup wizard guides users through initial configuration. Each step is validated before proceeding. Data is saved incrementally and finalized on completion.

### Try It

1. Add a "skip" button for optional steps
2. Implement autocomplete for job titles from common roles
3. Add a progress bar

---

## Chapter 31: Analytics Dashboard with Chart.js

### Learning Objectives
- Build analytics API endpoints
- Render charts with Chart.js
- Display summary statistics

### Analytics API

```python
# routes/analytics.py
from flask import Blueprint
from app_state import db
from . import api_response

analytics_bp = Blueprint("analytics", __name__, url_prefix="/api/analytics")


@analytics_bp.route("/summary")
def summary():
    """Get aggregate statistics."""
    return api_response(db.get_analytics_summary())


@analytics_bp.route("/daily")
def daily():
    """Get daily application counts for charting."""
    import flask
    days = flask.request.args.get("days", 30, type=int)
    return api_response(db.get_daily_analytics(days))
```

### Chart Rendering

```javascript
// static/js/analytics.js
import Chart from "chart.js/auto";

let chart = null;

export async function initAnalytics() {
    const summary = await apiFetch("/api/analytics/summary");
    renderSummary(summary.data);

    const daily = await apiFetch("/api/analytics/daily?days=30");
    renderChart(daily.data);
}

function renderSummary(data) {
    document.getElementById("analytics-total").textContent = data.total || 0;
    document.getElementById("analytics-applied").textContent = data.applied || 0;
    document.getElementById("analytics-errors").textContent = data.errors || 0;
    document.getElementById("analytics-avg-score").textContent =
        data.avg_score ? `${data.avg_score}/100` : "N/A";
    document.getElementById("analytics-companies").textContent = data.unique_companies || 0;
}

function renderChart(dailyData) {
    const ctx = document.getElementById("analytics-chart").getContext("2d");

    if (chart) chart.destroy();

    chart = new Chart(ctx, {
        type: "bar",
        data: {
            labels: dailyData.map(d => d.date),
            datasets: [
                {
                    label: "Applied",
                    data: dailyData.map(d => d.applied),
                    backgroundColor: "rgba(34, 197, 94, 0.7)",
                },
                {
                    label: "Total Found",
                    data: dailyData.map(d => d.total),
                    backgroundColor: "rgba(59, 130, 246, 0.7)",
                },
            ],
        },
        options: {
            responsive: true,
            plugins: {
                legend: { position: "top" },
            },
            scales: {
                y: { beginAtZero: true },
            },
        },
    });
}
```

### Summary

Chart.js renders daily application trends. The analytics API provides aggregate and time-series data.

### Try It

1. Add a pie chart for application status breakdown
2. Implement a 7-day vs 30-day toggle
3. Add platform comparison chart (LinkedIn vs Indeed)

---

## Chapter 32: Internationalization (i18n)

### Learning Objectives
- Implement a translation system
- Store translations in JSON files
- Apply translations with data attributes

### Locale Files

```json
// static/locales/en.json
{
    "app": {
        "page_title": "AutoApply — Job Application Dashboard",
        "skip_to_content": "Skip to main content"
    },
    "nav": {
        "dashboard": "Dashboard",
        "applications": "Applications",
        "analytics": "Analytics",
        "settings": "Settings",
        "knowledge_base": "Knowledge Base"
    },
    "bot": {
        "start": "Start Bot",
        "stop": "Stop Bot",
        "pause": "Pause",
        "running": "Running",
        "stopped": "Stopped",
        "paused": "Paused"
    },
    "dashboard": {
        "stat_applied": "Applied Today",
        "stat_found": "Jobs Found",
        "stat_errors": "Errors",
        "stat_duration": "Duration"
    },
    "wizard": {
        "welcome_title": "Welcome to AutoApply",
        "profile_step": "Your Profile",
        "search_step": "What jobs are you looking for?"
    },
    "errors": {
        "unauthorized": "Unauthorized — please restart the app",
        "rate_limited": "Too many requests — please wait",
        "server_error": "An unexpected error occurred"
    }
}
```

### Translation Engine

```javascript
// static/js/i18n.js
let locale = "en";
let translations = {};

export async function initI18n() {
    const resp = await fetch(`/api/locales?locale=${locale}`);
    translations = await resp.json();
    applyTranslations();
}

export function t(key) {
    return key.split(".").reduce((obj, k) => obj?.[k], translations) || key;
}

export function setLocale(localeCode) {
    locale = localeCode;
    initI18n();
}

function applyTranslations() {
    // Translate text content
    document.querySelectorAll("[data-i18n]").forEach(el => {
        el.textContent = t(el.dataset.i18n);
    });

    // Translate placeholders
    document.querySelectorAll("[data-i18n-placeholder]").forEach(el => {
        el.placeholder = t(el.dataset.i18nPlaceholder);
    });
}
```

### HTML Usage

```html
<h1 data-i18n="nav.dashboard">Dashboard</h1>
<button data-i18n="bot.start">Start Bot</button>
<input data-i18n-placeholder="form.email_placeholder" type="email">
```

### Backend i18n

```python
# core/i18n.py
import json
from pathlib import Path


def load_translations(locale: str = "en") -> dict:
    """Load translations for the given locale."""
    path = Path(__file__).parent.parent / "static" / "locales" / f"{locale}.json"
    if not path.exists():
        path = Path(__file__).parent.parent / "static" / "locales" / "en.json"
    return json.loads(path.read_text())


def translate(key: str, locale: str = "en") -> str:
    """Get a translation by dot-notation key."""
    translations = load_translations(locale)
    return key.split(".").reduce(lambda obj, k: obj.get(k, key), translations)
```

### Summary

The i18n system supports English and Spanish. Translations are loaded from JSON files. The frontend scans `data-i18n` attributes and replaces text in-place.

### Try It

1. Add Spanish translations to `es.json`
2. Implement a language switcher dropdown
3. Add pluralization support for counts
# Part 8: Desktop & Packaging

---

## Chapter 33: PyWebView Desktop Shell

### Learning Objectives
- Wrap the web app in a native window
- Implement system tray
- Ensure single instance

### Why PyWebView?

PyWebView creates a native desktop window that loads the Flask web app. It provides system tray integration and single-instance enforcement — without the complexity of Electron.

```python
# shell/main.py
import threading
import time
import logging
import webview

logger = logging.getLogger(__name__)


def launch_gui(host: str, port: int) -> None:
    """Launch the desktop window pointing to the Flask server."""
    url = f"http://{host}:{port}"

    # Wait for server to be ready
    import requests
    for _ in range(30):
        try:
            resp = requests.get(f"{url}/api/health", timeout=2)
            if resp.status_code == 200:
                break
        except requests.ConnectionError:
            time.sleep(1)

    # Create native window
    webview.create_window(
        title="AutoApply",
        url=url,
        width=1200,
        height=800,
        resizable=True,
        min_size=(800, 600),
    )

    webview.start(
        private_mode=False,
        storage_path=str(Path.home() / ".autoapply" / "webview"),
    )
```

### System Tray

```python
# shell/tray.py
import pystray
from PIL import Image
import threading


def create_tray(show_window_fn, quit_fn):
    """Create a system tray icon with a menu."""
    icon_image = Image.new("RGB", (64, 64), color=(34, 197, 94))

    menu = pystray.Menu(
        pystray.MenuItem("Show Window", show_window_fn),
        pystray.MenuItem("Quit", quit_fn),
    )

    icon = pystray.Icon("autoapply", icon_image, "AutoApply", menu)
    icon.run()
```

### Single Instance

```python
# shell/single_instance.py
import os
import sys
import tempfile
import atexit


class SingleInstance:
    """Ensure only one instance of the app runs at a time."""

    def __init__(self):
        self.lock_file = Path(tempfile.gettempdir()) / "autoapply.lock"
        self.fd = None

    def acquire(self) -> bool:
        try:
            self.fd = os.open(
                str(self.lock_file),
                os.O_CREAT | os.O_EXCL | os.O_RDWR,
            )
            atexit.register(self.release)
            return True
        except FileExistsError:
            return False

    def release(self):
        if self.fd is not None:
            os.close(self.fd)
            self.lock_file.unlink(missing_ok=True)
```

### Integration in run.py

```python
def main() -> None:
    parser = argparse.ArgumentParser()
    parser.add_argument("--gui", action="store_true", help="Launch desktop window")
    args = parser.parse_args()

    if args.gui:
        from shell.single_instance import SingleInstance
        if not SingleInstance().acquire():
            print("AutoApply is already running")
            sys.exit(1)

    port = _find_free_port()
    _setup_data_dirs()
    _configure_logging()

    from app import create_app
    app, sio = create_app()

    if args.gui:
        from shell.main import launch_gui
        threading.Thread(target=launch_gui, args=("127.0.0.1", port), daemon=True).start()

    sio.run(app, host="127.0.0.1", port=port, debug=False, allow_unsafe_werkzeug=True)
```

### Summary

PyWebView wraps the web app in a native desktop window. The system tray provides quick access. Single-instance enforcement prevents duplicate windows.

### Try It

1. Add minimize-to-tray on window close
2. Implement a startup notification (toast) when the server is ready
3. Add custom app icon to the window

---

## Chapter 34: PyInstaller Packaging

### Learning Objectives
- Create a standalone executable
- Bundle Python and dependencies
- Handle cross-platform builds

### PyInstaller Spec

```python
# autoapply.spec
import sys
from pathlib import Path

block_cipher = None

a = Analysis(
    ['run.py'],
    pathex=[],
    binaries=[],
    datas=[
        ('templates', 'templates'),
        ('static', 'static'),
        ('config', 'config'),
        ('db', 'db'),
        ('core', 'core'),
        ('bot', 'bot'),
        ('routes', 'routes'),
        ('shell', 'shell'),
    ],
    hiddenimports=[
        'gevent',
        'engineio.async_drivers.gevent',
        'pydantic',
        'keyring',
        'apscheduler',
    ],
    hookspath=[],
    runtime_hooks=[],
    excludes=[],
    win_no_prefer_redirects=False,
    win_private_assemblies=False,
    cipher=block_cipher,
    noarchive=False,
)

pyz = PYZ(a.pure, a.zipped_data, cipher=block_cipher)

exe = EXE(
    pyz,
    a.scripts,
    a.binaries,
    a.zipfiles,
    a.datas,
    [],
    name='AutoApply',
    debug=False,
    bootloader_ignore_signals=False,
    strip=False,
    upx=True,
    upx_exclude=[],
    runtime_tmpdir=None,
    console=False,
    disable_windowed_traceback=False,
    argv_emulation=False,
    target_arch=None,
    codesign_identity=None,
    entitlements_file=None,
    icon='shell/icons/icon.ico' if sys.platform == 'win32' else None,
)
```

### Build Script

```bash
# Build standalone executable
pip install pyinstaller
pyinstaller autoapply.spec

# Output in dist/AutoApply/
# dist/AutoApply/
# ├── AutoApply.exe (or AutoApply on Mac/Linux)
# ├── templates/
# ├── static/
# └── ... (bundled Python runtime)

# Cross-platform builds
# Windows: Run on Windows
# macOS:   Run on macOS
# Linux:   Run on Linux
```

### Summary

PyInstaller bundles everything into a single executable. Users download one file and run it — no Python, no dependencies to install.

### Try It

1. Build the executable for your platform
2. Add version information to the executable
3. Create a GitHub Actions workflow for automated builds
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
# Back Matter

---

## Appendix A: Full Dependency List

### Python Runtime

```
certifi==2024.6.2
charset-normalizer==3.3.2
click==8.1.7
Flask==3.0.3
Flask-SocketIO==5.3.6
gevent==24.2.1
gevent-websocket==0.10.1
greenlet==3.0.3
idna==3.7
itsdangerous==2.2.0
Jinja2==3.1.4
keyring==25.2.1
MarkupSafe==2.1.5
packaging==24.1
playwright==1.44.0
pyee==11.1.0
Pygments==2.18.0
python-dotenv==1.0.1
python-engineio==4.9.0
python-socketio==5.11.2
pydantic==2.7.4
pydantic-core==2.18.4
PyPDF2==3.0.1
PyYAML==6.0.1
regex==2024.5.15
requests==2.32.3
six==1.16.0
typing_extensions==4.12.2
urllib3==2.2.1
Werkzeug==3.0.3
yarl==1.9.4
```

### Optional Desktop

```
PyWebView==4.4.1
pystray==0.19.5
Pillow>=10.0.0
```

### Testing

```
pytest==8.2.2
pytest-cov==5.0.0
pytest-mock==3.14.0
pytest-asyncio==0.23.7
```

### Packaging

```
pyinstaller==6.6.0
```

### Frontend (loaded via CDN)

```
Socket.IO Client 4.7.4
Chart.js 4.4.1
```

---

## Appendix B: Database Schema

### `applications` Table

| Column | Type | Description |
|--------|------|-------------|
| id | INTEGER PK | Auto-increment primary key |
| platform | TEXT | Linkedin, Indeed, etc. |
| job_id | TEXT | Platform's job identifier |
| job_title | TEXT | Job title |
| company | TEXT | Company name |
| location | TEXT | Job location |
| url | TEXT | Full job URL |
| status | TEXT | applied, error, review, skipped, filtered |
| match_score | INTEGER | 0-100 match score |
| error_message | TEXT | Error details if status=error |
| applied_at | DATETIMESTAMP | When applied |
| created_at | DATETIMESTAMP | Row creation time |

### `profiles` Table

| Column | Type | Description |
|--------|------|-------------|
| id | INTEGER PK | Auto-increment |
| name | TEXT | Profile display name |
| first_name | TEXT | First name |
| last_name | TEXT | Last name |
| email | TEXT | Email address |
| phone | TEXT | Phone number |
| city | TEXT | City |
| state | TEXT | State/region |
| country | TEXT | Country |
| linkedin_url | TEXT | LinkedIn profile URL |
| portfolio_url | TEXT | Portfolio website |
| is_active | BOOLEAN | Currently active profile |

### `experience` Table

| Column | Type | Description |
|--------|------|-------------|
| id | INTEGER PK | Auto-increment |
| profile_id | INTEGER FK | References profiles.id |
| company | TEXT | Company name |
| role | TEXT | Job title at company |
| start_date | TEXT | Start date (YYYY-MM-DD) |
| end_date | TEXT | End date (or "Present") |
| description | TEXT | Role description |
| tech_stack | TEXT | Comma-separated technologies |

### `education` Table

| Column | Type | Description |
|--------|------|-------------|
| id | INTEGER PK | Auto-increment |
| profile_id | INTEGER FK | References profiles.id |
| institution | TEXT | School/university name |
| degree | TEXT | Degree type |
| field_of_study | TEXT | Major/field |
| start_year | INTEGER | Start year |
| end_year | INTEGER | End year |

### `search_criteria` Table

| Column | Type | Description |
|--------|------|-------------|
| id | INTEGER PK | Auto-increment |
| profile_id | INTEGER FK | References profiles.id |
| job_titles | TEXT | JSON array of titles |
| locations | TEXT | JSON array of locations |
| keywords_include | TEXT | JSON array of required keywords |
| keywords_exclude | TEXT | JSON array of excluded keywords |
| posted_within_days | INTEGER | Days since posting |

### `knowledge_base` Table

| Column | Type | Description |
|--------|------|-------------|
| id | INTEGER PK | Auto-increment |
| key | TEXT | Unique lookup key |
| value | TEXT | Stored value (JSON) |
| category | TEXT | resume, cover_letter, answer, etc. |
| updated_at | DATETIMESTAMP | Last update time |

### `analytics` Table

| Column | Type | Description |
|--------|------|-------------|
| id | INTEGER PK | Auto-increment |
| date | DATE | Date of record |
| total_found | INTEGER | Jobs found that day |
| total_applied | INTEGER | Jobs applied that day |
| total_errors | INTEGER | Errors that day |
| avg_match_score | REAL | Average match score |

### `config` Table

| Column | Type | Description |
|--------|------|-------------|
| key | TEXT PK | Configuration key |
| value | TEXT | Configuration value (JSON) |
| updated_at | DATETIMESTAMP | Last update time |

---

## Appendix C: API Reference

### Health

```
GET /api/health
Response: { "success": true, "data": { "status": "ok" } }
```

### Bot Control

```
POST /api/bot/start
Body: { "headless": true }
Response: { "success": true, "data": { "status": "running" } }

POST /api/bot/stop
Response: { "success": true, "data": { "status": "stopped" } }

POST /api/bot/pause
Response: { "success": true, "data": { "status": "paused" } }

GET /api/bot/status
Response: { "success": true, "data": { "status": "...", "appliedToday": 0, ... } }
```

### Applications

```
GET /api/applications
Query: ?status=applied&page=1&per_page=20&sort=applied_at&order=desc
Response: {
    "success": true,
    "data": [...],
    "total": 150,
    "page": 1,
    "per_page": 20
}

GET /api/applications/<id>
Response: { "success": true, "data": { ... } }

GET /api/applications/stats
Response: { "success": true, "data": { "total": ..., "applied": ..., "errors": ... } }
```

### Configuration

```
GET /api/config/
Response: { "success": true, "data": { ... full config ... } }

PUT /api/config/
Body: { "min_match_score": 80, ... }
Response: { "success": true, "data": { ... } }

GET /api/config/profile
Response: { "success": true, "data": { ... profile fields ... } }

PUT /api/config/profile
Body: { "first_name": "John", ... }
Response: { "success": true, "data": { ... } }

GET /api/config/setup/status
Response: { "success": true, "data": { "complete": false } }
```

### Experience

```
GET /api/experience
Response: { "success": true, "data": [...] }

POST /api/experience
Body: { "company": "Acme Corp", "role": "Engineer", "start_date": "2020-01", ... }
Response: { "success": true, "data": { ... } }

DELETE /api/experience/<id>
Response: { "success": true }
```

### Education

```
GET /api/education
Response: { "success": true, "data": [...] }

POST /api/education
Body: { "institution": "MIT", "degree": "B.S.", ... }
Response: { "success": true, "data": { ... } }

DELETE /api/education/<id>
Response: { "success": true }
```

### Knowledge Base

```
GET /api/knowledge-base
Response: { "success": true, "data": { "resume_template": "...", ... } }

PUT /api/knowledge-base
Body: { "resume_template": "...", "cover_letter_template": "..." }
Response: { "success": true }
```

### Analytics

```
GET /api/analytics/summary
Response: { "success": true, "data": { "total": ..., "applied": ..., ... } }

GET /api/analytics/daily?days=30
Response: { "success": true, "data": [{ "date": "2024-01-01", "applied": 5, ... }] }
```

### Search Criteria

```
GET /api/search-criteria
Response: { "success": true, "data": [...] }

POST /api/search-criteria
Body: { "job_titles": ["Software Engineer"], "locations": ["Remote"], ... }
Response: { "success": true, "data": { ... } }

DELETE /api/search-criteria/<id>
Response: { "success": true }
```

### Error Response Format

```json
{
    "success": false,
    "error": "Human-readable error message"
}
```

### Rate Limiting

- 30 requests per 60 seconds per IP
- Response code: 429 Too Many Requests

---

## Glossary

| Term | Definition |
|------|------------|
| Application | A single job submission, tracked with status and result |
| ATS | Applicant Tracking System — software used by employers to manage applications |
| Bot | The automated engine that searches and applies to jobs |
| Chromium | Headless browser used by Playwright for automation |
| Coverage | Percentage of code lines executed during testing |
| Dashboard | The main SPA screen showing real-time bot status and stats |
| Experience | Work history entries uploaded as part of the user profile |
| Feed | Real-time event stream of bot actions (found, applied, error, etc.) |
| Headless | Browser mode without visible UI — faster but harder to debug |
| i18n | Internationalization — support for multiple languages |
| KB | Knowledge Base — stored templates and answers for AI document generation |
| LLM | Large Language Model — the AI used for resume and cover letter generation |
| Match Score | 0-100 score comparing a job's requirements with the user's profile |
| Playwright | Browser automation library used to control Chromium |
| Platform | Job board or career site (LinkedIn, Indeed, etc.) |
| Profile | User's personal and professional information used in applications |
| Selenium | An alternative browser automation framework (not used in this project) |
| SPA | Single Page Application — JS-driven frontend that loads once |
| SocketIO | WebSocket-based protocol for real-time bidirectional communication |
| State Machine | Pattern controlling the bot's flow: searching, applying, paused, etc. |
| System Tray | OS-level icon for quick app access (minimize, quit) |
| Template | Jinja2 HTML template rendered server-side for initial page load |
| Test Client | Flask's built-in test client — no real server needed for route tests |
| WebSocket | Persistent connection for real-time data between server and client |
| Wizard | Multi-step setup form for initial configuration |
| XHR | XMLHttpRequest — traditional AJAX mechanism (SocketIO is preferred) |

---

## Index

- AI prompt building, Ch 18
- Analytics dashboard, Ch 31
- API token auth, Ch 36
- Applier (platform), Ch 15
- Auto-apply bot loop, Ch 24
- Blueprints (Flask), Ch 7
- Browser automation, Ch 10-12
- Browser fingerprinting, Ch 12
- Chart.js, Ch 31
- Configuration (Pydantic), Ch 5
- Constructor injection, throughout (preferred pattern)
- Coverage targets, Ch 35
- Database schema, Appendix B
- Desktop shell, Ch 33
- Error boundaries, Ch 8
- Error handlers (global), Ch 36
- Experience upload, Ch 21
- Flask app factory, Ch 4
- Glossary, above
- Headless browsing, Ch 11
- i18n system, Ch 32
- Immutable patterns, Ch 23 (and rule: common/coding-style.md)
- Integration testing, Ch 35
- Knowledge base, Ch 19
- LaTeX resume, Ch 23
- LinkedIn scraping, Ch 14
- LLM abstraction, Ch 18
- Login detection, Ch 27
- Match scoring, Ch 26
- Middleware, Ch 8
- Mocking Playwright, Ch 35
- Navigation (SPA), Ch 28
- OpenAPI/Swagger, Appendix C
- Playwright setup, Ch 10
- Platform searchers, Ch 13-14
- PostgreSQL, notes on (see skill: postgres-optimization)
- Prompt engineering, Ch 18
- PyInstaller, Ch 34
- PyWebView, Ch 33
- Rate limiting, Ch 36
- Real-time feed, Ch 29
- ReportLab PDF, Ch 20
- Repository pattern, Ch 6
- Resume generation, Ch 20-23
- Review gate, Ch 27
- Scoring engine, Ch 26
- Security, Ch 36
- Setup wizard, Ch 30
- Singleton enforcement, Ch 33
- Socket.IO, Ch 3, Ch 29
- SQLite, Ch 6
- State machine (bot), Ch 25
- System tray, Ch 33
- Test-driven development, Ch 35
- TF-IDF vectorizer, Ch 22
- Unit testing, Ch 35
- Validation (Pydantic), Ch 5
- Vector similarity, Ch 22
- Web scraping, Ch 10-12

---

*End of Book*
