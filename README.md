<div align="center">

# 🔍 SocialScour

**Multi-source social aggregator for rapid topic research.**  
Given a topic, pull Reddit, Hacker News and IndieHackers into a single ranked Markdown digest, and save Google Trends data beside it. The LLM runs locally.

[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white&style=flat-square)](https://www.python.org/)
[![Ollama](https://img.shields.io/badge/Ollama-local%20LLM-black?logo=ollama&logoColor=white&style=flat-square)](https://ollama.com)
[![Reddit](https://img.shields.io/badge/Reddit-public%20JSON%20API-FF4500?logo=reddit&logoColor=white&style=flat-square)](https://www.reddit.com)
[![Hacker News](https://img.shields.io/badge/Hacker%20News-Algolia%20API-FF6600?logo=ycombinator&logoColor=white&style=flat-square)](https://hn.algolia.com/api)
[![Google Trends](https://img.shields.io/badge/Google%20Trends-trendspy%2Fpytrends-4285F4?logo=google&logoColor=white&style=flat-square)](https://pypi.org/project/trendspy/)

[![Last Commit](https://img.shields.io/github/last-commit/Quadstronaut/SocialScour?style=flat-square)](https://github.com/Quadstronaut/SocialScour/commits/master)
[![Repo Size](https://img.shields.io/github/repo-size/Quadstronaut/SocialScour?style=flat-square)](https://github.com/Quadstronaut/SocialScour)
[![Top Language](https://img.shields.io/github/languages/top/Quadstronaut/SocialScour?style=flat-square)](https://github.com/Quadstronaut/SocialScour)

---

[![Overview](https://img.shields.io/badge/Overview-0077B5?style=for-the-badge)](#overview)
[![Install](https://img.shields.io/badge/Install-28a745?style=for-the-badge)](#install)
[![Quick Start](https://img.shields.io/badge/Quick%20Start-17a2b8?style=for-the-badge)](#quick-start)
[![CLI Reference](https://img.shields.io/badge/CLI%20Reference-6f42c1?style=for-the-badge)](#cli-reference)
[![MCP Setup](https://img.shields.io/badge/MCP%20Setup-fd7e14?style=for-the-badge)](#mcp-setup)
[![Config](https://img.shields.io/badge/Config-dc3545?style=for-the-badge)](#configuration)
[![Output](https://img.shields.io/badge/Output-20c997?style=for-the-badge)](#output-structure)
[![Sources](https://img.shields.io/badge/Sources-6610f2?style=for-the-badge)](#sources)

</div>

---

> [!NOTE]
> **Maintenance:** not actively developed. The last code change was in May 2026.

> [!WARNING]
> On 2026-12-31, with default settings, only Hacker News supplied posts: Reddit answered the default User-Agent with HTTP 403, and the IndieHackers page the scraper reads returned HTTP 404. A custom `REDDIT_USER_AGENT` and other networks were not tested.

<a id="overview"></a>
## 🗺️ Overview

SocialScour answers the question: *"Is this a real problem people care about?"*  
It fetches, ranks, and summarises posts using a local Ollama LLM, with no cloud API keys. The summarising stays on your machine; your topic is still sent to the sources being searched. The output artifact is a plain `.md` file ready for decision-support.

### At a Glance

| Dimension | Detail |
|---|---|
| **Data sources** | Reddit, Hacker News, IndieHackers, Google Trends |
| **LLM backend** | Ollama (always) — `qwen3-coder:30b` for reasoning, `bge-m3` for embeddings |
| **Entry points** | `scour` CLI · `social-scraper-mcp` MCP server |
| **Auth required** | None is configured (public APIs and scrapers only). Reddit currently refuses the default User-Agent |
| **Output** | Markdown digest + full audit trail (`ranked.jsonl`, `meta.json`) |
| **Cache** | SQLite — 30-day TTL, keyed by post ID + model + role |
| **Privacy** | LLM and stored data stay local; search queries go to the sources |

### Entry Points

| Entry point | Driver | Command |
|---|---|---|
| `scour` CLI | Ollama (local, free) | `scour ask "your topic"` |
| `social-scraper-mcp` | Ollama (MCP tools) | See [MCP Setup](#mcp-setup) |

---

<a id="data-flow"></a>
## 🔄 Data Flow

```mermaid
flowchart TD
    topic["🏷️ Topic / No Topic"]

    subgraph Fetch["Fetch Layer"]
        R["Reddit<br/>(public .json API)"]
        HN["Hacker News<br/>(Algolia API)"]
        IH["IndieHackers<br/>(HTML scraper)"]
        GT["Google Trends<br/>(trendspy / pytrends)"]
    end

    subgraph Rank["Rank Layer"]
        EMB["bge-m3<br/>Embeddings"]
        SCORE["Relevance Scorer<br/>(ranked.jsonl)"]
    end

    subgraph Summarise["Summarise Layer"]
        LLM["qwen3-coder:30b<br/>(Ollama)"]
        MD["summary.md"]
    end

    subgraph Drivers["Entry Points"]
        CLI["scour CLI"]
        MCP["social-scraper-mcp<br/>(Claude Code / MCP host)"]
    end

    topic --> CLI
    topic --> MCP
    CLI --> Fetch
    MCP --> Fetch

    R & HN & IH --> SCORE
    GT --> RAW["raw/google_trends.json<br/>(saved, not summarised)"]
    EMB --> SCORE
    SCORE --> LLM
    LLM --> MD
```

---

<a id="requirements"></a>
## ⚙️ Requirements

- **Python** ≥ 3.11
- **[Ollama](https://ollama.com)** running locally (`ollama serve`)
- Models pulled:

```bash
ollama pull qwen3-coder:30b   # reasoning / summarization
ollama pull bge-m3:latest     # embeddings (relevance ranking)
```

- `trendspy` for Google Trends (installed automatically; `pytrends` is an optional fallback you install yourself)

---

<a id="install"></a>
## 📦 Install

```bash
git clone https://github.com/Quadstronaut/SocialScour.git
cd SocialScour
pip install -e .
```

Confirm the install:

```bash
scour --help
```

---

<a id="quick-start"></a>
## 🚀 Quick Start

```bash
# Research a topic across all four sources (30-day window)
scour ask "local LLM coding assistants"

# Pin specific subreddits when you know the community (bypasses LLM discovery)
scour ask "Linux server hardening audit tools" \
  --subreddits sysadmin,selfhosted,linuxadmin,devops,cybersecurity \
  --window-days 90

# Narrow to specific sources
scour ask "open source billing tools" --sources reddit,hn --window-days 14

# --summarizer claude is accepted but has no effect; Ollama is always used
scour ask "container orchestration trends" --summarizer claude

# Discover what's trending without a topic
scour discover --top-n 5 --window-days 7

# Browse past runs
scour list
scour timeline <slug>
```

The interactive PowerShell launcher (`Scour-Sentiments.ps1`) wraps these commands with menus if you prefer not to type flags.

> [!TIP]
> Always run `scour` from the repo root, or pass `--out` with an absolute path. The defaults (`data/`, `cache/`) resolve relative to your **current working directory**.

---

<a id="cli-reference"></a>
## 📖 CLI Reference

<a id="scour-ask"></a>
### `scour ask <TOPIC>`

Fetch + rank + summarise posts about `TOPIC`. Writes `data/runs/<slug>_<timestamp>/summary/summary.md`.

| Flag | Default | Description |
|---|---|---|
| `--window-days N` | `30` | How far back to look (days) |
| `--sources LIST` | all | Comma-separated: `reddit,hn,indiehackers,trends` (aliases: `ih`, `google_trends`) |
| `--subreddits LIST` | *(auto-discover)* | Comma-separated subreddit names; bypasses LLM-driven discovery |
| `--model MODEL` | `qwen3-coder:30b` | Ollama model for summarization |
| `--summarizer NAME` | `ollama` | Accepted and stored in `meta.json`; has no effect on pipeline execution |
| `--out PATH` | `data` | Root folder for run output |

<a id="scour-discover"></a>
### `scour discover`

Fetch trending titles from configured sources, pick the top-N, and run `ask` on each.

| Flag | Default | Description |
|---|---|---|
| `--window-days N` | `30` | Lookback window |
| `--top-n N` | `5` | How many trending topics to dig into |
| `--sources LIST` | all | Same aliases as `ask` |
| `--model MODEL` | `qwen3-coder:30b` | Ollama model |
| `--out PATH` | `data` | Output root |

> [!NOTE]
> The CLI asks the LLM to pick topics; it is not the `smolagents.CodeAgent` loop in the design spec. The run stops after 5 steps, and each source's trend fetch counts as one, so with all sources only 2 topics are analysed even though `--top-n` defaults to 5.

<a id="scour-timeline"></a>
### `scour timeline <SLUG>`

Print the chronological digest history for a topic slug (stored in `data/topics/<slug>/timeline.md`).

<a id="scour-list"></a>
### `scour list`

List recent runs newest-first.

| Flag | Default | Description |
|---|---|---|
| `--data-root PATH` | `data` | Output root |
| `--limit N` | `20` | Max rows to show |

---

<a id="mcp-setup"></a>
## 🔌 MCP Setup

`social-scraper-mcp` exposes four tools to Claude Code (or any MCP host):

| Tool | Returns | Description |
|---|---|---|
| `ask` | `{run_dir, summary_path, one_line_status}` | Run the `ask` pipeline. Returns paths only — no content |
| `discover` | `{run_dir, summary_path, one_line_status}` | Run the `discover` loop. Same shape |
| `read_summary` | file content | Read `summary.md` from a `run_dir` |
| `read_timeline` | file content | Read the timeline for a topic slug |

`ask` and `discover` return only paths. Call `read_summary` or `read_timeline` as the explicit opt-in to retrieve content.

### Add to Claude Code config

Register it with Claude Code:

```bash
claude mcp add social-scraper -- social-scraper-mcp
```

Or add this to `.mcp.json` in your project:

```json
{
  "mcpServers": {
    "social-scraper": {
      "command": "social-scraper-mcp"
    }
  }
}
```

> [!IMPORTANT]
> The MCP server requires Ollama to be running. If Ollama is unreachable, `ask`/`discover` return `{"error": "ollama_unreachable", ...}`.

> [!WARNING]
> **Known limitation:** `_impl_ask` in the MCP server does not expose a `subreddits` parameter. Until that is added, subreddit discovery always uses the LLM path. Use the `scour` CLI with `--subreddits` if you need to pin communities.

---

<a id="configuration"></a>
## 🛠️ Configuration

No config file — all settings are CLI flags or environment variables:

| Env var | Default | Description |
|---|---|---|
| `OLLAMA_BASE_URL` | `http://localhost:11434` | Ollama server URL |
| `OLLAMA_TIMEOUT` | `1800` | Per-request timeout in seconds |
| `REDDIT_USER_AGENT` | *(generic UA string)* | Override the Reddit user-agent |

---

<a id="output-structure"></a>
## 📂 Output Structure

Each run writes to `data/runs/<slug>_<timestamp>/`:

```
data/runs/<slug>_<timestamp>/
├── meta.json          ← run parameters, per-source stats, warnings, topic-confidence
├── raw/               ← raw fetched posts per source (.jsonl) + Google Trends blob (.json)
├── ranked.jsonl       ← all posts with relevance scores and reasons (full audit trail)
└── summary/
    └── summary.md     ← the final digest
```

Per-topic history: `data/topics/<slug>/timeline.md`

The LLM call cache lives at `cache/ollama_calls.sqlite` (30-day TTL, keyed by post ID + model name + role).

---

<a id="sources"></a>
## 📡 Sources

| Source | Mechanism | Notes |
|---|---|---|
| Reddit | Public JSON API (no auth, no PRAW) | Rate-limited (2 s + jitter). **Currently blocked:** the default User-Agent gets HTTP 403. |
| Hacker News | Algolia search API | Free, no auth. Fetches stories and comments. |
| IndieHackers | HTML scraper (BeautifulSoup) | **Currently broken:** the one page it reads, `ideas-and-validation`, returns HTTP 404. |
| Google Trends | `trendspy` (primary) / `pytrends` (fallback) | Unofficial API; occasional 429s treated as best-effort. |

> [!NOTE]
> The Reddit client uses the public `.json` endpoint with no API credentials. You can set a descriptive `REDDIT_USER_AGENT` value; whether that lifts the 403 is not verified.

---

<a id="known-issues"></a>
## 🐛 Known Issues & Gaps

<details>
<summary>Expand known issues</summary>

- **Relative path defaults** — `data/` and `cache/` resolve relative to CWD. Run from the repo root or use `--out` with an absolute path.
- **`--summarizer claude` has no effect** — the flag is accepted and stored in `meta.json` but nothing in the pipeline branches on it. Ollama is always used for all pipeline steps.
- **LLM-driven subreddit discovery** selects general communities for niche topics. Use `--subreddits` to pin communities when you know them.
- **`scour discover` analyses fewer topics than `--top-n`** when several sources are on (see [`scour discover`](#scour-discover)).
- **MCP `ask` tool missing `subreddits` param** — pin subreddits via the CLI for now.
- No `--version`, `--dry-run`, `--explain`, or `scour doctor` subcommand yet.

</details>

---

<a id="development"></a>
## 🧪 Development

```bash
pip install -e ".[dev]"

# Fast unit tests (no network, no Ollama)
pytest -m component

# Full workflow tests with fakes
pytest -m workflow

# All non-e2e tests
pytest

# Live e2e (requires running Ollama + real APIs)
pytest tests/e2e --e2e -v
```

---

<a id="license"></a>
## 📄 License

MIT. The repository has no `LICENSE` file. Author: Quadstronaut.

Wiki: [github.com/Quadstronaut/SocialScour/wiki](https://github.com/Quadstronaut/SocialScour/wiki)
