# Reddit Scraper + Summarizer

Scrapes Reddit posts and comments, summarizes them using a local LLM, and outputs structured JSON and human-readable Markdown digests.

## Installation

Experimental output from a coding-agent comparison. Not maintained; use `scour` from the repository root instead.

Needs Python 3.11+ and Ollama on `localhost:11434`. From this folder:

```bash
pip install -e .
reddit-scrape --subreddit selfhosted --limit 10
```

Results are written to `data/` as JSON and Markdown. `reddit-scrape --help` lists all options.
