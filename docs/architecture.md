# How the SEC EDGAR MCP server works

A read-only MCP server that gives an AI assistant numbers from SEC filings, each one tagged with the filing it came from. No language model sits between the filing and the answer.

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

## 1. The client calls a tool

Any MCP client starts `sec-edgar-mcp` over stdio and gets 18 `fs_*` tools: company lookup, filings list, reported XBRL series with restatements flagged, a fundamentals snapshot, comparison of up to 8 companies, one Item of a filing, Form 4 insider trades, price history, a DCF calculator that fetches nothing, and the signal tools.

Source: `src/fin_sets/server.py`.

## 2. core.py talks to the SEC

`core.py` has no MCP imports, so it tests offline. It sends the contact `User-Agent` the SEC requires, throttles to about 8 requests per second (the SEC cap is 10), retries with backoff, and caches responses on disk with a TTL. Filing XML goes through `defusedxml`.

Source: `src/fin_sets/core.py`.

## 3. Market data is optional

Price history uses Yahoo's unofficial chart endpoint. Prediction-market signals read public Polymarket and Kalshi APIs. Both can change without notice; the README says so.

Source: `src/fin_sets/core.py` (`price_history`), `src/fin_sets/signals_mkt.py`.

## 4. The collector builds a signal store

`sec-edgar-collect sec` sweeps the EDGAR daily index (Form 4, 144, 8-K, 13D/G, NT, 424B, 25-NSE). Signal rules in `signals_sec.py` and `signals_mkt.py` turn filings and markets into rows with a dedupe key. `outcomes.py` stores price bars, resolves 1, 5, 10 and 20 day forward returns, and grades each signal type against an equal-weight control.

Source: `src/fin_sets/collect.py`, `src/fin_sets/signals_sec.py`, `src/fin_sets/outcomes.py`, `src/fin_sets/store.py`.

## 5. The server only reads the store

The MCP tools open SQLite with `mode=ro`. Only the collector writes. There are no order, transfer or account tools.

Source: `src/fin_sets/server.py` (`store.connect(readonly=True)`), `src/fin_sets/store.py`.

## Same picture, fewer labels

```mermaid
flowchart LR
  Client[MCP client] -->|stdio| Server[server.py: 18 fs_* tools]
  Server --> Core[core.py: HTTP, throttle, cache]
  Core -->|8 req/s| SEC[sec.gov, data.sec.gov]
  Core -.-> Mkt[Yahoo, Polymarket, Kalshi]
  Core --> Cache[(disk cache)]
  Collector[sec-edgar-collect] --> Signals[signal rules] --> DB[(SQLite signal store)]
  Collector --> Outcomes[forward returns vs control] --> DB
  Server -->|read-only| DB
```
