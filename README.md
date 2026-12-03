<div align="center">

# Axiom Dispatch — AI Research Intelligence Aggregator
### Autonomous Multi-Source Research Synthesis, Spoken Transcript Mining & IEEE Briefing Platform

[![Python 3.12+](https://img.shields.io/badge/python-3.12+-blue.svg?logo=python&logoColor=white)](https://www.python.org/)
[![PostgreSQL 16](https://img.shields.io/badge/postgresql-16-336791.svg?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Package Manager: uv](https://img.shields.io/badge/managed%20by-uv-DE5FE9.svg?logo=astral&logoColor=white)](https://github.com/astral-sh/uv)
[![LLM: Gemini 3.5 / 3 Flash & OpenAI](https://img.shields.io/badge/LLM-Gemini%20%7C%20OpenAI-4285F4.svg?logo=google&logoColor=white)](https://aistudio.google.com/)
[![Render: Live Web Portal](https://img.shields.io/badge/Render-Live%20Portal-46E3B7.svg?logo=render&logoColor=white)](https://ai-research-aggregator.onrender.com/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

*An autonomous multi-agent pipeline that scrapes frontier AI lab feeds and technical YouTube video transcripts, stores structured literature in PostgreSQL, synthesizes deep technical digests with Gemini / OpenAI, ranks research against each subscriber's profile, and delivers responsive IEEE-styled HTML emails with attached A4 PDF compendiums.*

> **Live Web Portal (Author-Only Cloud Edition):** **[https://ai-research-aggregator.onrender.com/](https://ai-research-aggregator.onrender.com/)**
>
> *The hosted Render portal (`deployment-part-2`) is operated exclusively for the **Author's personal use** (Resend's free `onboarding@resend.dev` sender does not allow sending to external domains without a custom domain, and Render's Free Tier pauses 24-hour background timers after 15 minutes of inactivity). To run the full pipeline for **your own email or any friend/colleague**, follow the **`main` branch local guide** below!*

</div>

---

## Branches at a Glance

This repository maintains two dedicated, production-hardened branches for different runtime environments:

| Feature / Aspect | `main` Branch (Local Computer Pipeline) | `deployment-part-2` Branch (Author-Only Render Cloud) |
|:---|:---|:---|
| **Designed For** | Running full end-to-end briefings locally for **any recipient** | **Author-only personal cloud portal** hosted on Render Free Tier |
| **Live URL** | Runs locally on `http://127.0.0.1:8000`–`8010` | **[https://ai-research-aggregator.onrender.com/](https://ai-research-aggregator.onrender.com/)** |
| **Primary Email Transport** | Gmail SMTP TLS with automatic port failover (`587` STARTTLS -> `465` SSL) | Resend HTTPS API (`443`) via `onboarding@resend.dev` (Author inbox only) |
| **Backup Email Transport** | Automatic Resend HTTPS API (`443`) fallback if all SMTP ports are blocked and `RESEND_API_KEY` is set | Automatic Gmail SMTP (`587`/`465`) fallback if `RESEND_API_KEY` is unset |
| **Execution Mode** | `uv run python scripts/manual_send.py --full --email <address>` | Click **Run Pipeline Now** in the live portal (sleeps when idle on Free Tier) |
| **Infrastructure Config** | Docker PostgreSQL (`docker-compose.yml`) + local `.env` | Managed Render Blueprint (`render.yaml`: Docker Web Service + PostgreSQL 16) |
| **Web Portal Privacy** | Editable recipient & local port auto-selection (`8000`–`8010`) | Author-Only locked & masked PII (`RENDER=true`) + DB-backed YouTube management |
| **YouTube Cloud Blocking Mitigation** | Runs from residential/local IP directly + `r.jina.ai` fallback | `r.jina.ai` `@handle` resolver fallback + optional `YOUTUBE_PROXY` env var |

---

## System Architecture

```mermaid
flowchart TD
    subgraph Ingestion["Sourcing & Ingestion"]
        YT["YouTube Technical Channels (RSS)"] --> Runner["Ingestion Runner (app/scrapers/runner.py)"]
        OA["OpenAI News & Research RSS"] --> Runner
        ANT["Anthropic News & Engineering RSS"] --> Runner
        Runner --> Extract["Content & Transcript Extraction (yt-dlp, youtube-transcript-api, r.jina.ai fallback)"]
        Extract --> ArticlesDB[("PostgreSQL: articles")]
    end

    subgraph Synthesis["LLM Synthesis & Storage"]
        ArticlesDB --> Summarizer["DigestAgent (app/agent/summarizer.py)"]
        Summarizer --> Gemini["DualLLMClient (Gemini model cascade -> OpenAI fallback)"]
        Gemini --> DigestDB[("PostgreSQL: digest")]
    end

    subgraph Personalization["Multi-Agent Ranking"]
        DigestDB --> Ranker["UserRankingAgent (app/agent/ranking_agent.py)"]
        SubDB[("PostgreSQL: subscribers")] --> Ranker
        Ranker --> Tier1["Tier 1: Featured Strategic Deep Dives (max 2/source)"]
        Ranker --> Tier2["Tier 2: Ecosystem Radar & Quick Takes"]
        Tier1 --> RankingsDB[("PostgreSQL: user_digest_rankings")]
        Tier2 --> RankingsDB
    end

    subgraph Delivery["IEEE Publication & Delivery"]
        RankingsDB --> EmailAgent["EmailDeliveryAgent (app/agent/email_agent.py)"]
        EmailAgent --> PDF["ReportLab A4 PDF Generator"]
        EmailAgent --> HTML["IEEE Transactions HTML Builder"]
        PDF --> EmailSvc["EmailService (SMTP 587/465 <-> Resend HTTPS 443)"]
        HTML --> EmailSvc
    end
```

---

## Relational Database Schema

Managed via SQLAlchemy 2.0 on PostgreSQL 16 (with `init_db` auto-creating schema migrations and seeding defaults):

- `sources`: Monitored YouTube channels, OpenAI feeds, and Anthropic feeds (`is_active`, `last_scraped_at`).
- `articles`: Deduplicated ingested articles and spoken transcripts (`external_id`, `raw_content`, `is_summarized`).
- `digest`: 1:1 LLM-synthesized half-page digests (`summary`, `problem_statement`, `solution_statement`, `key_insights`, `model_used`).
- `subscribers`: Subscriber email, display name, role (`bio_or_role`), expertise level, interests, and custom ranking directives.
- `user_digest_rankings`: Personalized `0–100` calibrated score, rank position, tier (`featured` | `quick_bite`), and practitioner takeaways per subscriber and `batch_date`.
- `digests`: Legacy historical compiled briefings archive table.

---

## Key Reliability Features

- **Resilient Gemini Model Cascade**: Automatically fails over from `gemini-3.5-flash` -> `gemini-3-flash-preview` -> `gemini-3.5-flash-lite` on both transient `503`/`504` overloads and `429` rate limits, with per-call HTTP timeouts (`30s` summarization, `45s` ranking) and OpenAI / offline fallbacks.
- **Anti-Bot Blog Extraction**: Automatically falls back to the Jina Reader endpoint (`https://r.jina.ai/{url}`) when upstream article sites return HTTP `403` or `429` (`ENABLE_READER_FALLBACK=true`).
- **Quiet-Day Window Expansion**: When running a full scrape with lookback `<= 48h` yields zero items (e.g., quiet news cycles), `AggregationRunner` (`expand_if_empty=True`) automatically widens the window to `168h` (7 days).
- **Zero-Conflict Port & Email Failover**:
  - `app/web/server.py` automatically selects the next open local port (`8000`–`8010`) if port `8000` is busy, and exposes `HEAD /` and `GET /healthz` for cloud healthchecks.
  - `EmailService` on `main` fails over `587` -> `465` SSL -> Resend `443` HTTPS when outbound SMTP is filtered.

---

## 1. Step-by-Step: Pull Code to Your Laptop & Receive the Email (`main` branch)

Follow these steps to clone the repository onto your local computer, configure your API keys privately in `.env`, start PostgreSQL, and run the complete pipeline to **receive a live PDF intelligence briefing in your inbox**.

### Step 1: Clone & Install Dependencies

Prerequisites: **Git**, **Python 3.12+**, **[uv](https://github.com/astral-sh/uv)**, and **Docker Desktop** (for PostgreSQL).

```bash
git clone https://github.com/Dhruv-Chugh/AI-research-aggregator.git
cd AI-research-aggregator
git checkout main

# Install all dependencies and CLI entry points into .venv
uv sync
```

### Step 2: Obtain API Keys & Configure Local `.env`

Copy the template file (`.env` is strictly excluded by `.gitignore` and stays only on your laptop):

```bash
cp .env.example .env
```

Generate the required credentials:
- **Gemini API Key (`GEMINI_API_KEY`)**: Create a free key at [Google AI Studio](https://aistudio.google.com/).
- **Gmail 16-Character App Password (`SMTP_PASSWORD`)**: Standard Gmail passwords do not work for SMTP. Enable 2-Step Verification on your Google Account and generate an App Password at [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords).
- **Optional Resend Key (`RESEND_API_KEY`)**: Only needed if your local network/ISP blocks outbound SMTP ports `587` and `465`.

Edit `.env` and fill in your credentials:

```ini
# PostgreSQL (matches docker-compose.yml defaults)
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/ai_news_db

# Recipient & Display Name
RECIPIENT_EMAIL=your_email@gmail.com
SUBSCRIBER_NAME=Your Name

# Primary Local Email Delivery: Gmail SMTP TLS (16-char Google App Password)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_gmail@gmail.com
SMTP_PASSWORD=abcd efgh ijkl mnop

# Optional Backup Email Delivery (used automatically on main if ports 587/465 are blocked)
# RESEND_API_KEY=re_your_resend_api_key
# RESEND_FROM_EMAIL=The AI Dispatch <onboarding@resend.dev>

# LLM API Key (Google AI Studio: https://aistudio.google.com/)
GEMINI_API_KEY=your_gemini_api_key_here
```

### Step 3: Start PostgreSQL & Initialize Tables

```bash
# Start PostgreSQL container
docker compose up -d postgres
# (If you already created a standalone 'ai_news_postgres' container earlier, run: docker start ai_news_postgres)

# Create tables and seed sources/subscriber from config/ and .env
uv run python -m app.database.init_db --seed
```

### Step 4: Verify Prerequisites (Preflight Check)

Confirm PostgreSQL connectivity, API keys, and email ports (`587` / `465` / Resend `443`) are healthy before running:

```bash
uv run python scripts/manual_send.py --preflight
```

### Step 5: Run Full End-to-End Pipeline & Send Email

Run the entire pipeline from fresh web scraping -> PostgreSQL storage -> LLM summarization -> personalized ranking -> IEEE A4 PDF compilation -> live email delivery in **one command**:

```bash
# Full end-to-end pipeline for the configured recipient in .env (last 24 hours)
uv run python scripts/manual_send.py --full

# Full end-to-end pipeline sent directly to any custom recipient email address
uv run python scripts/manual_send.py --full --email recipient@example.com

# Expand lookback window to 7 days (168 hours) to capture recent YouTube uploads if 24h has none
uv run python scripts/manual_send.py --full --hours 168
```

> **How `--email` & lookback windows work:**
> - Passing `--email <address>` automatically registers that subscriber in PostgreSQL if needed, ranks research against their profile, builds a personalized IEEE PDF, and delivers via Gmail SMTP (587 -> 465 failover).
> - YouTube Shorts are excluded automatically. If your monitored YouTube channels have not uploaded a full-length video in the last 24 hours, pass `--hours 168` (or `--hours 48`) so recent videos are included alongside OpenAI/Anthropic posts.

Helpful preview option:

```bash
# Preview locally only: saves HTML & PDF inside exports/briefings/ without sending an email
uv run python scripts/manual_send.py --full --dry-run
```

> **Windows 11 Smart App Control Note (`os error 4551`):** If Windows Application Control blocks `uv`'s `.venv\Scripts\python.exe` stub with `os error 4551: An Application Control policy has blocked this file`, run the installed Python 3.12 binary directly against `.venv\Lib\site-packages` in PowerShell:
> ```powershell
> $env:PYTHONPATH = ".;.venv\Lib\site-packages"
> & "$env:APPDATA\uv\python\cpython-3.12-windows-x86_64-none\python.exe" scripts/manual_send.py --full
> ```
> Alternatively, install the officially signed Python 3.12 installer from [python.org](https://www.python.org/downloads/windows/) and recreate `.venv` with `py -3.12 -m venv .venv`.

Every run exports archival copies of the compiled HTML email and A4 PDF report to `exports/briefings/` (gitignored).

### Step 6: Customize Sources & YouTube Preferences via JSON Files

You can customize which YouTube channels are scraped and how video transcripts are prioritized in briefings using the two configuration files in the `config/` directory:

#### 1. Managing Monitored YouTube Channels (`config/sources.json`)

Monitored YouTube channels are defined in the `youtube_channels` array in [`config/sources.json`](config/sources.json):

```json
{
  "youtube_channels": [
    {
      "name": "Two Minute Papers",
      "channel_id": "UCbfYPyITQ-7l4upoX8nvctg",
      "handle": "@TwoMinutePapers",
      "url": "https://www.youtube.com/@TwoMinutePapers",
      "is_active": true
    },
    {
      "name": "Think School",
      "channel_id": "UCKZozRVHRYsYHGEyNKuhhdA",
      "handle": "@thinkschool",
      "url": "https://www.youtube.com/@thinkschool",
      "is_active": true
    }
  ]
}
```

- **Adding a new channel:**
  1. Find the channel's `channel_id` (starts with `UC`): Visit the YouTube channel page, view page source and search for `channel_id` (or check its RSS feed URL `https://www.youtube.com/feeds/videos.xml?channel_id=UC...`).
  2. Add an entry with `name`, `channel_id`, `handle`, `url`, and `"is_active": true`.
- **Enabling / Disabling a channel:** Set `"is_active": false` to temporarily mute a channel from scraping without deleting its configuration.
- **Applying changes to PostgreSQL:** After editing `config/sources.json`, re-sync into the database with:
  ```bash
  uv run python -m app.database.init_db --seed
  ```
  *(Running `manual_send.py --full` or starting the portal also auto-syncs `sources.json` to PostgreSQL on startup.)*

#### 2. Tuning YouTube Ranking & Filtering Preferences (`config/subscriber_preferences.json`)

How YouTube video content is scored and presented in your briefing is configured in [`config/subscriber_preferences.json`](config/subscriber_preferences.json):

```json
{
  "preferred_sources": [
    "Anthropic",
    "OpenAI",
    "YouTube"
  ],
  "max_featured_per_source": 2,
  "interests": [
    "Autonomous Multi-Agent Systems",
    "Inference Scaling & LLM Reasoning",
    "Distributed Neural Architectures & Compute Scaling"
  ],
  "ranking_instructions": "Prioritize production architectures, open-weights releases, and practical implementation details. De-prioritize high-level corporate hype and financing rounds."
}
```

- **`preferred_sources`**: Controls which sources are included in your personalized briefing. To exclude YouTube videos entirely, remove `"YouTube"` from the list.
- **`max_featured_per_source`** (default `2`): Limits the maximum number of items from any single source type (e.g. YouTube) in the top **Tier 1: Featured Strategic Deep Dives**. This ensures high-frequency video channels do not crowd out research papers from Anthropic or OpenAI.
- **`interests`**: The LLM extracts spoken transcripts from videos and computes a relevance score (0–100) by matching the content against your technical interest topics.
- **`ranking_instructions`**: Direct prompt instructions passed to Gemini/OpenAI to guide scoring. You can tune this to prioritize specific video styles (e.g., *"Favor deep technical architecture walkthroughs over podcast banter"*).
- **Applying changes:** Preferences are synced to PostgreSQL on startup of `uv run ai-form` or when saved through the local web portal.

### Step 7: Customize Preferences via the Local Web Portal (Optional)

Launch the FastAPI configuration portal (`http://127.0.0.1:8000`, automatically selecting `8001`–`8010` if `8000` is occupied) to add/remove YouTube channels, toggle OpenAI/Anthropic sources, tune ranking directives, or trigger runs visually:

```bash
uv run ai-form
# Or on Windows PowerShell / CMD:
.\run_portal.bat
```

### Individual Stage CLI Reference (`main`)

| Command | Purpose |
|:---|:---|
| `uv run python scripts/manual_send.py --preflight` | Check PostgreSQL, Gemini/OpenAI keys, SMTP ports `587`/`465`, and Resend readiness |
| `uv run python scripts/manual_send.py --full` | Full end-to-end pipeline: scrape, summarize, rank, build PDF, and send live email |
| `uv run python scripts/manual_send.py --full --email <address>` | Full end-to-end pipeline targeting a specific recipient email address |
| `uv run python scripts/manual_send.py --full --hours 168` | Full end-to-end pipeline expanded to a 7-day lookback window |
| `uv run python -m app.database.init_db --seed` | Sync updated YouTube channels from `config/sources.json` to PostgreSQL |
| `uv run python -m app.scrapers.runner` | Ingest new YouTube transcripts and OpenAI/Anthropic articles into PostgreSQL |
| `uv run python -m app.agent.summarizer` | Summarize unsummarized PostgreSQL articles into table `digest` |
| `uv run python -m app.agent.ranking_agent --run-now` | Score and rank digests into table `user_digest_rankings` |
| `uv run python -m app.agent.email_agent --send` | Render IEEE HTML + ReportLab PDF and send live emails |
| `uv run python -m app.agent.email_agent --dry-run` | Export IEEE HTML + PDF previews to `exports/briefings/` without emailing |
| `uv run ai-form` | Start configuration portal + 24h APScheduler locally |

---

## 2. Author-Only Cloud Portal on Render (`deployment-part-2` branch)

**Live Front-End Portal:** **[https://ai-research-aggregator.onrender.com/](https://ai-research-aggregator.onrender.com/)**

Render deployments track the `deployment-part-2` branch using [`render.yaml`](https://github.com/Dhruv-Chugh/AI-research-aggregator/blob/deployment-part-2/render.yaml), which provisions a **Docker Web Service** (`ai-research-aggregator`) + **Managed PostgreSQL 16** (`ai-news-db`) and routes live email over HTTPS via **Resend** (because free cloud hosts block outbound SMTP ports `587`/`465`).

### How the Hosted Frontend Works & Why It Is Restricted to the Author

1. **Resend Domainless Sandbox Constraint (`onboarding@resend.dev`):** Resend's free testing sender (`onboarding@resend.dev`) enforces a strict `403 Forbidden` domain gate: emails can **only** be sent to the single email address registered on the Author's Resend account unless a custom domain is purchased and verified.
2. **Author-Only Cloud Mode (`system.author_only_mode = true`):**
   - When `RENDER=true` or `ENVIRONMENT=production`, `GET /api/config` masks the configured email (`u***@domain.com`) and omits `name` so public visitors cannot scrape private PII.
   - The web UI (`app/web/templates/index.html`) displays the **Author-Only Cloud Edition** notice and locks `#subEmail` / `#subName`.
   - `POST /api/config` locks email identity to the server's `RECIPIENT_EMAIL` while persisting updates to **Role, Expertise Level, Technical Interests, Ranking Directives, Lookback Window, Max Featured Per Source, Lab Toggles, and Monitored YouTube Channels** directly in Managed PostgreSQL 16.
   - `sync_subscriber_to_db()` keeps only the Author's row `is_active = True` in `subscribers`.
3. **Render Free Tier Sleep Behavior (No 24-Hour Auto-Send):** Render Free Web Services automatically spin down after **15 minutes of inactivity**, pausing internal background timers. Therefore, **24-hour automated background email is not active** on Render Free Tier — whenever the Author wants a briefing, they open the live portal, wait ~30–50 seconds for wake-up if idle, and click **Run Pipeline Now**.

### Step-by-Step Guide: Publish Your Own Instance on Render

To deploy this cloud portal for **your own inbox** on Render's Free Tier:

1. **Fork & Select Branch:** Fork `https://github.com/Dhruv-Chugh/AI-research-aggregator` and make sure your **`deployment-part-2`** branch is up to date.
2. **Create Free API Accounts:**
   - Get a **Google Gemini API Key** (`GEMINI_API_KEY`) from [Google AI Studio](https://aistudio.google.com/).
   - Create a free **Resend** account at [resend.com](https://resend.com/) and generate a **Resend API Key** (`RESEND_API_KEY`). Use that exact signup email address as your `RECIPIENT_EMAIL` (unless you verify a custom domain in Resend and set `RESEND_FROM_EMAIL`).
3. **Create a Render Blueprint:**
   - Sign in to the [Render Dashboard](https://dashboard.render.com/) -> click **New +** -> **Blueprint**.
   - Connect your forked GitHub repository and choose branch **`deployment-part-2`**.
   - Render detects [`render.yaml`](https://github.com/Dhruv-Chugh/AI-research-aggregator/blob/deployment-part-2/render.yaml) and provisions both `ai-research-aggregator` (Docker Web Service) and `ai-news-db` (PostgreSQL 16).
4. **Fill Required Environment Variables (`sync: false`):**
   Enter these in the Blueprint form (or under **Service -> Environment**):

| Env Key | Required? | Purpose |
|:---|:---|:---|
| `GEMINI_API_KEY` | **Yes** | Google AI Studio key for digest synthesis & ranking |
| `RESEND_API_KEY` | **Yes** | Resend HTTPS API key for cloud email delivery (`443`) |
| `RECIPIENT_EMAIL` | **Yes** | Author/Owner email address matching your Resend account |
| `SUBSCRIBER_NAME` | **Yes** | Author display name shown in greeting & PDF cover |
| `RESEND_FROM_EMAIL` | Preset | Defaults to `The AI Dispatch <onboarding@resend.dev>` |
| `GEMINI_MODEL` | Preset | Primary model (`gemini-3.5-flash`) |
| `GEMINI_FALLBACK_MODELS` | Preset | Comma-separated fallbacks (`gemini-3-flash-preview,gemini-3.5-flash-lite`) |
| `YOUTUBE_PROXY` | Optional | HTTP/HTTPS proxy URL if cloud datacenter IP hits YouTube transcript limits |
| `OPENAI_API_KEY` | Optional | Secondary LLM provider fallback |
| `SMTP_USER` / `SMTP_PASSWORD` | Optional | Fallback SMTP credentials if `RESEND_API_KEY` is removed |

5. **Verify Live Deployment & Trigger Your First Email:**
   - Wait for Render deploy logs to confirm `GET /healthz HTTP/1.1 200 OK` and `Your service is live`.
   - Open your Render URL (`https://<your-service>.onrender.com`), tune your YouTube channels (`@handle`, URL, or `UC...` ID) and interests -> click **Save Preferences**, then click **Run Pipeline Now** and monitor Render **Logs** for `Live email successfully sent via Resend`.

---

## 3. Running Headless Scheduler with Docker Compose (Local)

`docker-compose.yml` provisions `ai_postgres` and a headless scheduler container (`ai_aggregator`, with port `8000` unbound so it never collides with `uv run ai-form`):

```bash
docker compose up --build -d
docker compose logs -f ai-aggregator
```

*(Note: If you already run a standalone `ai_news_postgres` container on port `5432`, stop it before running `docker compose up -d`, or use `docker start ai_news_postgres` directly with the CLI commands above.)*

---

## 4. Automated Test Suite

Tests cover scrapers, content extraction (`r.jina.ai` fallback), PostgreSQL repositories, Gemini failover/rate-limit cascade, personalized ranking, ReportLab PDF generation, email transport failover, and FastAPI portal endpoints:

```bash
# Run core unit & integration suite
uv run python -m pytest tests/ --ignore=tests/test_web_server.py

# Run FastAPI web portal & PII-masking suite
uv run python -m pytest tests/test_web_server.py
```

*(Running `test_web_server.py` separately avoids Windows sandbox socketpair conflicts when using restricted shells.)*

---

## Security & Privacy

- **Secrets Never Committed**: `.env`, `.env.*` (except `.env.example`), `*.pem`, `*.key`, `*.db`, `*.sqlite3`, `*.log`, and generated PDFs/HTMLs under `exports/` are strictly excluded via [`.gitignore`](.gitignore). Verified zero live API keys (`GEMINI_API_KEY`, `RESEND_API_KEY`, `OPENAI_API_KEY`), SMTP passwords, or cloud DB hostnames exist in tracked files or commit history.
- **Private Cloud Secrets (`render.yaml`)**: Sensitive environment variables (`RECIPIENT_EMAIL`, `SUBSCRIBER_NAME`, `GEMINI_API_KEY`, `RESEND_API_KEY`, `SMTP_USER`, `SMTP_PASSWORD`) are marked `sync: false` in `render.yaml` and live exclusively inside Render's private Environment Dashboard.
- **Cloud Portal Privacy (`Author-Only Mode`)**: On Render (`RENDER=true` or `ENVIRONMENT=production`), `GET /api/config` redacts the configured email (`u***@domain.com`), omits `name`, and locks the UI recipient fields while preserving the target address in PostgreSQL.
- **No Personal Defaults in Repo**: Codebase defaults use neutral placeholders (`subscriber@example.com` / `AI Research Subscriber`) and resolve real credentials exclusively from runtime environment variables.

---

## License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for details.
