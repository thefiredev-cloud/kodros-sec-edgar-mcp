# kodros-sec-edgar-mcp

A read-only MCP server that gives an AI assistant numbers from SEC EDGAR filings. Every figure comes back with the filing it came from: accession number, form, filed date and XBRL tag.

Part of the [Kodros](https://kodros.ai) local AI stack.

## On your hardware

- Does: gives any MCP client numbers from SEC filings. The client decides which model it uses, local or not.
- Needs: Python 3.12 on any machine. No GPU. No language model sits in the data path.
- Network use: it reads public data over the internet from sec.gov and data.sec.gov. Price history uses Yahoo's unofficial chart endpoint, and prediction-market reads use public Polymarket and Kalshi APIs. The cache and the signal database stay on your disk.

## How it works

An assistant asks for a number; the server pulls it from the filing and hands it back with the accession number, form, date and XBRL tag.

```mermaid
flowchart LR
  subgraph b0["Your machine"]
    server["MCP server<br/>server.py, 18 fs_* tools over stdio"]
    core["core.py<br/>HTTP, throttle, cache, EDGAR normalizing"]
    cache[("Disk cache<br/>~/.cache/sec-edgar-mcp")]
    collector["Collector CLI<br/>sec-edgar-collect: daily index sweep"]
    signals["Signal rules<br/>signals_sec.py, signals_mkt.py"]
    outcomes["Outcome grading<br/>1, 5, 10, 20 day forward returns vs control"]
    db[("Signal store<br/>SQLite, ~/.local/share/sec-edgar-mcp")]
  end
  client["MCP client<br/>any assistant, its own model"]
  sec["SEC EDGAR<br/>sec.gov, data.sec.gov"]
  mkt["Market data<br/>Yahoo chart, Polymarket, Kalshi"]
  client ==>|"stdio tool calls"| server
  server ==>|"lookup, series, filings"| core
  core ==>|"about 8 req/s, contact User-Agent"| sec
  core -.->|"prices, markets"| mkt
  core -->|"TTL cache"| cache
  server -->|"read-only open"| db
  collector -->|"new filings"| signals
  signals -->|"insert, dedupe key"| db
  collector -->|"resolve, grade"| outcomes
  outcomes -->|"bars, outcomes"| db
  collector -.->|"fetch"| core
```

1. **Tools over stdio.** `server.py` exposes 18 `fs_*` tools: company lookup, XBRL series with restatements flagged, a snapshot, comparison of up to 8 companies, one Item of a filing, Form 4 trades, price history, a DCF calculator that fetches nothing, and signal queries.
2. **One HTTP core.** `core.py` sends the contact `User-Agent` the SEC requires, throttles to about 8 requests per second, retries, and caches on disk. It has no MCP imports, so it tests offline.
3. **Optional market data.** Yahoo's chart endpoint for prices, public Polymarket and Kalshi APIs for prediction-market signals.
4. **A collector grades signals.** `sec-edgar-collect` sweeps the EDGAR daily index, writes signals to SQLite, and scores each signal type against an equal-weight control over 1, 5, 10 and 20 day forward returns.
5. **The server never writes.** Tools open the signal store read-only. No order, transfer or account tools. Missing data is null, never zero.

Walkthrough with source paths: [docs/architecture.md](docs/architecture.md). Step-by-step build: [BUILD.md](BUILD.md).

## Stack

Python 3.12, FastMCP 3, httpx, defusedxml for filing XML, SQLite, uv, pytest.

## Run

```sh
uv sync
export SEC_EDGAR_USER_AGENT="my-app you@example.com"   # required by the SEC
uv run pytest
uv run sec-edgar-mcp                                     # stdio MCP server
uv run sec-edgar-collect sec --days 2                    # fill the signal store
```

MCP client config:

```json
{ "mcpServers": { "sec-edgar": {
  "command": "uv", "args": ["run", "--directory", "/path/to/kodros-sec-edgar-mcp", "sec-edgar-mcp"],
  "env": { "SEC_EDGAR_USER_AGENT": "my-app you@example.com" } } } }
```

Optional: `SEC_EDGAR_CACHE` (default `~/.cache/sec-edgar-mcp`) and `SEC_EDGAR_DB` (default `~/.local/share/sec-edgar-mcp/signals.db`).

## Status and limits

- Version 0.1.0. The offline test suite covers the math, signal scoring, XML entity rejection and outcome grading. Live smoke scripts in `tests/` need network.
- Requests to sec.gov are throttled to about 8 per second, under the SEC limit of 10.
- Price data uses Yahoo's unofficial chart endpoint, which can change without notice. Prediction market reads use public Polymarket and Kalshi APIs.
- The signal universe is today's liquid tickers, so backtests carry survivorship bias.
- No order, transfer or account tools. Output is research data, not investment advice.

## License

Copyright 2026 Tanner Osterkamp. All rights reserved. See [LICENSE](LICENSE). The source is public to read; ask before reuse.
