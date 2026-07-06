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
