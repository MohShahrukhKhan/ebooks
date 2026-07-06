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
