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
