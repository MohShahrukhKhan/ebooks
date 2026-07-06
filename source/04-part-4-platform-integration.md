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
