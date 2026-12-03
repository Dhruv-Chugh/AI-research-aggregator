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
> *This live Render deployment is operated exclusively for the **Author's personal use** (Resend's free `onboarding@resend.dev` sender does not allow sending to external domains without a custom domain). Because this runs on **Render's Free Tier**, **only `Run Pipeline Now` works** — you will **not** receive automated emails after 24 hours since the server sleeps after 15 minutes of inactivity. Also, any YouTube channel added or changed via the frontend applies **for that running instance only** and resets back to [`config/sources.json`](config/sources.json) when Render restarts.*

</div>

---

## Branches at a Glance

This repository maintains two dedicated, production-hardened branches for different runtime environments:

| Feature / Aspect | `main` Branch (Local Computer Pipeline) | `deployment-part-2` Branch (Author-Only Render Cloud) |
|:---|:---|:---|
| **Designed For** | Running full end-to-end briefings locally for **any recipient** | **Author-only personal cloud portal** hosted on Render Free Tier |
| **Live URL** | Runs locally on `http://127.0.0.1:8000`–`8010` | **[https://ai-research-aggregator.onrender.com/](https://ai-research-aggregator.onrender.com/)** |
| **Primary Email Transport** | Gmail SMTP TLS with automatic port failover (`587` STARTTLS -> `465` SSL) | Resend HTTPS API (`443`) via `onboarding@resend.dev` (Author inbox only) |
| **Backup Email Transport** | Automatic Resend HTTPS API (`443`) fallback if all SMTP ports are blocked | Automatic Gmail SMTP (`587`/`465`) fallback if `RESEND_API_KEY` is unset |
| **Execution Mode** | `uv run python scripts/manual_send.py --full --email <address>` | **Only `Run Pipeline Now` works** (no 24h auto-emails on Render Free Tier) |
| **Infrastructure Config** | Docker PostgreSQL (`docker-compose.yml`) + local `.env` | Managed Render Blueprint (`render.yaml`: Docker Web Service + PostgreSQL 16) |
| **Web Portal Privacy** | Editable recipient & local port auto-selection (`8000`–`8010`) | Author-Only locked & masked PII (`RENDER=true`) + session-only YT UI edits |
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
        PDF --> EmailSvc["EmailService (Resend HTTPS 443 <-> SMTP 587/465)"]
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
- **YouTube Datacenter Proxy Support**: Set optional `YOUTUBE_PROXY` in cloud hosts when datacenter IPs hit YouTube caption blocks.
- **Web Healthchecks & Cloud Privacy**: Exposes `GET /healthz` and `HEAD /` for Render healthchecks, and automatically redacts subscriber PII in `GET /api/config` when running on Render (`RENDER=true`).

---

## 1. Author-Only Cloud Portal on Render (`deployment-part-2` branch)

**Live Front-End Portal:** **[https://ai-research-aggregator.onrender.com/](https://ai-research-aggregator.onrender.com/)**

Render deployments track the `deployment-part-2` branch using [`render.yaml`](render.yaml), which provisions a **Docker Web Service** (`ai-research-aggregator`) + **Managed PostgreSQL 16** (`ai-news-db`) and routes live email over HTTPS via **Resend** (because free cloud hosts block outbound SMTP ports `587`/`465`).

### How the Hosted Frontend Works & Free Tier Limitations

1. **Resend Domainless Sandbox Constraint (`onboarding@resend.dev`):** Resend's free testing sender (`onboarding@resend.dev`) enforces a strict domain security gate: emails can **only** be sent to the single email address registered on the Author's Resend account unless a paid custom domain is verified (`403 Forbidden` for any other recipient).
2. **Author-Only Cloud Mode (`system.author_only_mode = true`):**
   - When `RENDER=true` or `ENVIRONMENT=production`, `GET /api/config` masks the configured email (`u***@domain.com`) and omits `name` so public visitors cannot scrape private PII.
   - The frontend ([`app/web/templates/index.html`](app/web/templates/index.html)) displays the **Author-Only Cloud Edition** badge/notice and locks `#subEmail` and `#subName`.
   - `POST /api/config` keeps email identity locked to the server's `RECIPIENT_EMAIL` while updating **Role, Expertise Level, Technical Interests, Ranking Directives, Lookback Window, Max Featured Per Source, and Lab Toggles**.
   - `sync_subscriber_to_db()` keeps only the Author's row `is_active = True` in `subscribers`.
3. **Only `Run Pipeline Now` Works (No Automated 24-Hour Email):** Because this service runs on **Render's Free Tier**, the web container automatically spins down (sleeps) after **15 minutes of inactivity**, pausing internal background schedulers. **You will NOT receive any automated email after 24 hours** — only clicking **Run Pipeline Now** in the live portal triggers scraping, summarization, ranking, PDF generation, and email delivery.
4. **YouTube Channels Added via Frontend Are Session-Only (Reset to `config/sources.json` on Restart):** Any YouTube channel added, toggled, or removed through the live web portal applies **only to that active running instance** (it does **not** permanently modify [`config/sources.json`](config/sources.json) in GitHub). When Render sleeps and restarts, the startup initializer (`seed_initial_data(..., force_sources=True)`) resets monitored YouTube channels back to **only the channels defined in [`config/sources.json`](config/sources.json)**. To add a YouTube channel permanently on Render, edit [`config/sources.json`](config/sources.json) and push to `deployment-part-2`.

### Step-by-Step Guide: Publish Your Own Instance on Render

To deploy this cloud portal for **your own inbox** on Render's Free Tier:

1. **Fork & Select Branch:** Fork `https://github.com/Dhruv-Chugh/AI-research-aggregator` and verify your **`deployment-part-2`** branch contains `Dockerfile` and `render.yaml`.
2. **Create Free API Accounts:**
   - Generate a **Google Gemini API Key** (`GEMINI_API_KEY`) at [Google AI Studio](https://aistudio.google.com/).
   - Create a free **Resend** account at [resend.com](https://resend.com/) and generate a **Resend API Key** (`RESEND_API_KEY`). Use that exact Resend signup email as your `RECIPIENT_EMAIL` (unless you verify a custom domain and update `RESEND_FROM_EMAIL`).
3. **Deploy via Render Blueprint:**
   - Open the [Render Dashboard](https://dashboard.render.com/) -> click **New +** -> **Blueprint**.
   - Connect your forked GitHub repository and select branch **`deployment-part-2`**.
   - Render detects [`render.yaml`](render.yaml) and provisions both `ai-research-aggregator` (Docker Web Service) and `ai-news-db` (Managed PostgreSQL 16).
4. **Configure Required Environment Variables (`sync: false`):**
   Fill in these secrets during Blueprint setup (or later under **Service -> Environment**):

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
   - Wait for Render logs to show `GET /healthz HTTP/1.1 200 OK` and `Your service is live`.
   - Open `https://<your-service>.onrender.com`, customize your YouTube channels (`@handle`, URL, or `UC...` Channel ID) and research topics -> click **Save Preferences**, then click **Run Pipeline Now**.
   - Monitor Render **Logs** to confirm:
     ```text
     Sending briefing via Resend HTTP API ...
     Live email successfully sent via Resend (id=...) to: <RECIPIENT_EMAIL> with attachment Daily_AI_Briefing_YYYY-MM-DD.pdf
     ```

---

## 2. Run Full End-to-End Pipeline Locally (`main` branch)

To run scraping, database storage, LLM summarization, personalized ranking, PDF compilation, and live email delivery **directly on your local computer**, use the **`main`** branch:

### Step 1: Clone & Switch to `main`

Prerequisites: **Python 3.12+**, **[uv](https://github.com/astral-sh/uv)**, and **Docker Desktop**.

```bash
git clone https://github.com/Dhruv-Chugh/AI-research-aggregator.git
cd AI-research-aggregator
git checkout main

# Install dependencies into .venv
uv sync
```

### Step 2: Configure `.env`

```bash
cp .env.example .env
```

Set your local credentials inside `.env` (`.env` is gitignored and never leaves your computer):

```ini
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/ai_news_db
RECIPIENT_EMAIL=your_email@gmail.com
SUBSCRIBER_NAME=Your Name

# Primary Local Email Delivery: Gmail SMTP TLS (16-char Google App Password)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_gmail@gmail.com
SMTP_PASSWORD=abcd efgh ijkl mnop

# Optional Backup Email Delivery (automatic fallback on main if 587/465 are blocked)
# RESEND_API_KEY=re_your_resend_api_key
# RESEND_FROM_EMAIL=The AI Dispatch <onboarding@resend.dev>

GEMINI_API_KEY=your_gemini_api_key_here
```

### Step 3: Start PostgreSQL & Initialize Database

```bash
docker compose up -d postgres
# Or if starting a pre-existing container: docker start ai_news_postgres

uv run python -m app.database.init_db --seed
```

### Step 4: Verify & Run Full Pipeline

```bash
# 1. Verify PostgreSQL, API keys, and email ports (587 / 465 / Resend 443)
uv run python scripts/manual_send.py --preflight

# 2. Run FULL pipeline (Scrape -> PostgreSQL -> Summarize -> Rank -> PDF -> Live Email)
uv run python scripts/manual_send.py --full

# Optional: send full end-to-end briefing to any custom recipient email address
uv run python scripts/manual_send.py --full --email recipient@example.com

# Optional: widen lookback to 7 days (168h) if YouTube channels haven't posted in 24h
uv run python scripts/manual_send.py --full --hours 168

# Optional: save HTML & PDF locally under exports/briefings/ without emailing
uv run python scripts/manual_send.py --full --dry-run

# Optional: launch Web Configuration Portal (auto-picks free port 8000-8010)
uv run ai-form
```

> **Windows 11 Smart App Control Note (`os error 4551`):** If Windows blocks `.venv\Scripts\python.exe`, run the installed `uv` Python 3.12 binary directly: `$env:PYTHONPATH=".;.venv\Lib\site-packages"; & "$env:APPDATA\uv\python\cpython-3.12-windows-x86_64-none\python.exe" scripts/manual_send.py --full`.

### Individual Stage CLI Reference (`main`)

| Command | Purpose |
|:---|:---|
| `uv run python scripts/manual_send.py --preflight` | Verify PostgreSQL, LLM keys, SMTP `587`/`465`, and Resend readiness |
| `uv run python scripts/manual_send.py --full` | End-to-end run: scrape, summarize, rank, build PDF, and email live |
| `uv run python -m app.scrapers.runner` | Scrape YouTube transcripts + OpenAI/Anthropic feeds into PostgreSQL |
| `uv run python -m app.agent.summarizer` | Generate technical digests into table `digest` |
| `uv run python -m app.agent.ranking_agent --run-now` | Score and rank digests into table `user_digest_rankings` |
| `uv run python -m app.agent.email_agent --send` | Build IEEE HTML + ReportLab PDF and send live emails |
| `uv run python -m app.agent.email_agent --dry-run` | Export local HTML + PDF previews to `exports/briefings/` |

---

## 3. Running Headless Scheduler with Docker Compose

`docker-compose.yml` provisions `ai_postgres` and a headless scheduler container (`ai_aggregator`, with port `8000` unbound so it never collides with local `uv run ai-form`):

```bash
docker compose up --build -d
docker compose logs -f ai-aggregator
```

---

## 4. Automated Test Suite

Tests cover scrapers, content extraction (`r.jina.ai` fallback), PostgreSQL repositories, Gemini failover/rate-limit cascade, personalized ranking, ReportLab PDF generation, Resend/SMTP delivery, and FastAPI portal endpoints:

```bash
# Run core unit & integration suite
uv run python -m pytest tests/ --ignore=tests/test_web_server.py

# Run FastAPI web portal & PII-masking suite
uv run python -m pytest tests/test_web_server.py
```

---

## Security & Privacy

- **Secrets Never Committed**: `.env`, `.env.*` (except `.env.example`), `*.pem`, `*.key`, `*.db`, `*.sqlite3`, `*.log`, and generated PDFs/HTMLs under `exports/` are strictly excluded via [`.gitignore`](.gitignore). Verified zero live API keys (`GEMINI_API_KEY`, `RESEND_API_KEY`, `OPENAI_API_KEY`), SMTP passwords, or cloud DB hostnames exist in tracked files or commit history.
- **Private Cloud Secrets (`render.yaml`)**: Sensitive environment variables (`RECIPIENT_EMAIL`, `SUBSCRIBER_NAME`, `GEMINI_API_KEY`, `RESEND_API_KEY`, `SMTP_USER`, `SMTP_PASSWORD`) are marked `sync: false` in `render.yaml` and live exclusively inside Render's private Environment Dashboard.
- **Cloud Portal Privacy (`Author-Only Mode`)**: On Render (`RENDER=true` or `ENVIRONMENT=production`), `GET /api/config` redacts the configured email (`u***@domain.com`), omits `name`, and locks the UI recipient fields while preserving the target address in PostgreSQL.
- **No Personal Defaults in Repo**: Codebase defaults use neutral placeholders (`subscriber@example.com` / `AI Research Subscriber`) and resolve real credentials exclusively from runtime environment variables.

---

## License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for details.
