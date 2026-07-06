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
