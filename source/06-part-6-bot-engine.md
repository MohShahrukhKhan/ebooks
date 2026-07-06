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
