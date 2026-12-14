# modular-etl-pipeline

**English** | [Türkçe](README.tr.md)

A modular web data ingestion pipeline written in Python. It extracts blog articles from [mahfiegilmez.com](https://www.mahfiegilmez.com), turns the HTML into structured records and stores them as JSON.

The current version covers the **Extract** stage, with light parsing and JSON output. It is intended to grow into a full ETL pipeline feeding a data warehouse.

## How It Works

```text
Home page ──► Article links ──► Article pages ──► Parsed records ──► data/articles.json
 network.py     parser.py         network.py         parser.py           storage.py
```

1. Fetch the blog's home page.
2. Collect the article links found on it.
3. Fetch each article, waiting a random 0.8–1.5 seconds between requests to avoid straining the server.
4. Extract the title, publication date, URL and content.
5. Save all records to a single JSON file.

## Project Structure

```text
modular-etl-pipeline/
├── src/
│   ├── config.py       # URLs, CSS selectors, paths, request settings
│   ├── logger.py       # Console and file logging
│   ├── network.py      # HTTP requests and error handling
│   ├── parser.py       # HTML parsing with BeautifulSoup
│   └── storage.py      # JSON persistence
├── main.py             # Pipeline orchestrator
├── requirements.txt    # Dependencies
└── pyproject.toml      # Project metadata
```

The `data/` directory is created at runtime and is ignored by Git.

## Getting Started

You need Python 3 and Git.

```bash
git clone https://github.com/YusufAliRencuz/modular-etl-pipeline.git
cd modular-etl-pipeline

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

pip install -r requirements.txt
python main.py
```

## Output

| File | Content |
|---|---|
| `data/articles.json` | Extracted articles (overwritten on each run) |
| `data/scraper.log` | Application logs (appended on each run) |

Record format:

```json
[
    {
        "title": "Article title",
        "date": "Publication timestamp",
        "url": "Article URL",
        "content": "Article text"
    }
]
```

Missing dates and URLs are recorded as `"Unknown"`, and missing content as an empty string. Pages without a title are skipped.

## Design Decisions

- **Separation of concerns:** networking, parsing, storage and configuration live in separate modules.
- **Central configuration:** selectors and request settings are kept in `config.py`.
- **Two-level logging:** `INFO` and above go to the console; `DEBUG` and above go to the log file.
- **Fault tolerance:** a failed request or an unparsable page is logged and skipped, and the run continues.

## Current Limitations

- Only articles linked from the home page are collected (no pagination).
- There is no incremental loading; each run rewrites the output file.
- Parsing depends on the site's current HTML structure.
- A failed write is logged but not reported back to the orchestrator.
- There are no automated tests yet.

## Disclaimer

This project is for educational purposes. Article content belongs to its original author and is not distributed in this repository.

## Author

[YusufAliRencuz](https://github.com/YusufAliRencuz)
