# Typeahead Search

An autocomplete and typeahead search application modeling the text suggestion capabilities found in modern search systems and digital storefronts. The platform serves the most popular queries matching a user's typed prefix, dynamically refreshing underlying popularity statistics upon search submission. The backend architecture highlights low-latency suggestion retrieval, structured query-count storage, distributed caching via consistent hashing, and high-throughput write reduction utilizing batched background writes.

## Quick start

```bash
npm install
npm run load     # seed the dataset (~120k queries) into SQLite
npm start        # serves the API + UI on http://localhost:3000
```

Open <http://localhost:3000> to test

## Tech Stack

| Layer | Choice | Rationale |
|---|---|---|
| Backend | Node.js + Express | Straightforward architecture, highly legible and widely adopted |
| Store | SQLite (`better-sqlite3`) | ACID compliant, embedded in a single file, requires no standalone database server |
| Cache | Redis (3 logical nodes) + consistent hashing | Distributed cache topology routed by a dedicated hash ring |
| Frontend | Vanilla HTML/CSS/JS | Clean, zero-build asset pipeline that remains easily human-readable |

> **Cache Infrastructure:** The caching layer is divided into 3 logical nodes. A consistent-hashing implementation (`ring.js`) assigns prefix ownership to specific nodes. These logical nodes map to three separate Redis databases (`0`, `1`, `2`) on a single Redis instance, isolated through distinct client clients. If Redis is unavailable, the application gracefully reverts to an in-process local cache while maintaining the exact same hash ring layout. This allows the codebase to run reliably by changing the underlying storage driver without altering the routing architecture. Active caching environments can be verified using GET /stats or GET /cache/debug.

### Running Redis (Optional but Recommended)

```bash
docker run -d --name typeahead-redis -p 6379:6379 redis:7-alpine
```

Running this Docker container prompts the system to connect automatically. If the container is omitted, the local in-memory fallback engages.

## Architecture

```
 Browser (public/)
   │  GET /suggest        POST /search        GET /trending
   ▼
 Express (src/server.js)
   │                         │                    │
   ▼                         ▼                    ▼
 suggest.js               batch.js             trending.js
   │  cache-first            │  buffer +           │  decay +
   ▼                         ▼  flush              ▼  blend
 cache.js  ──ring.js──►  (logical nodes)        db.js (SQLite)
   │  consistent hashing                           ▲
   └───────────── miss → read ─────────────────────┘
```

For a comprehensive breakdown of architectural design trade-offs, consult docs/ARCHITECTURE.md.

## API Documentation

| Method & path                         | Purpose                | Notes |
|---------------------------------------|------------------------|-------|
| `GET /suggest?q=<prefix>&mode=`       | Fetch suggestions      | `mode=basic` (default) or `mode=trending`; returns ≤10 sorted by count |
| `POST /search` `{ "query": "..." }`   | Record a search        | Returns `{ "message": "Searched" }` |
| `GET /trending?limit=N`               | Trending searches      | Ranked by recency-aware score |
| `GET /cache/debug?prefix=<prefix>`    | Inspect cache routing  | Shows the owning node and hit/miss |
| `GET /stats`                          | Performance report     | Cache hit rate, DB reads/writes, write-reduction, p50/p95/p99 |

### Examples

```bash
curl "http://localhost:3000/suggest?q=iph"
```
# {"query":"iph","cache":"miss","node":"cache-node-2","tookMs":3.0,
#  "suggestions":[{"query":"iphone","count":100000}, ...]}

```bash
curl "http://localhost:3000/suggest?q=iph"     # Subsequent request -> "cache":"hit", ~0.04 ms
```

## System Implementation Details

* **Typeahead Suggestions:** The `GET /suggest` endpoint processes and normalizes inbound prefixes, determines the responsible cache node, and executes a ranged SQLite scan (`query >= prefix AND query < prefix+￿`) on a cache miss. Results are ranked, saved to the cache node, and limited to 10 entries sorted by total count. This workflow safely handles empty states, zero-match scenarios, and mixed casing.
* **Search Submission:** The `POST /search` handler replies instantly with a { `"message": "Searched"`} confirmation message while passing the query string off to an internal queuing pipeline for deferred, aggregated batch processing.
* **Query-Count Storage:** Modeled in SQLite via a specialized table: `queries(query PK, count, last_searched, trend_score)`.
* **Distributed Cache + Consistent Hashing:** The `ring.js` file builds an MD5-backed hashing ring configured with 150 virtual nodes for each logical node. The routing module `cache.js` assigns keys across the Redis nodes (DB 0/1/2). Cached payloads expire automatically after a designated TTL or undergo targeted eviction when counts update. Run the hash-demo script to inspect keys distribution and verify that node changes redistribute only roughly 1/N of existing keys.
* **Trending Searches:** Calculated inside `trending.js` by combining lifetime query frequency with a time-decayed recency weight (using a 1 hour half-life). This design ensures short-term traffic spikes naturally diminish over time instead of dominating rankings indefinitely.
* **Batch Writes:** Managed by `batch.js` to safeguard database throughput. Inbound searches accumulate in an in-memory buffer, combine duplicate entries, and execute a single transactional write to SQLite every 2 seconds or upon reaching 200 distinct terms. The resulting system efficiency can be evaluated by checking the write-reduction metric via `/stats`.

## Dataset

Seeding data populates the environment with a deterministic, Zipf-distributed mock dataset of roughly 120,000 phrases pulled from standard category taxonomies. This produces search logs mimicking real-world human input where query frequency matches a realistic 1/rank distribution curve. Target volume can be modified with flags: `node scripts/load-data.js --target 150000`.

## Project Layout
```
src/
 config.js     All configurable parameters and environment variables
 normalize.js  Input string processing for queries and prefixes
 db.js         SQLite initialization, range query executions, and batch transactions
 ring.js       Consistent-hashing ring implementation (MD5 with virtual nodes)
 cache.js      Redis logical nodes routing layer featuring an in-memory fallback system
 suggest.js    Cache-first retrieval workflow combined with output scoring
 trending.js   Recency-aware ranking calculations using time decay and blending
 batch.js      Write-behind storage buffering and transactional flushing logic
 metrics.js    Instrumentation hooks capturing operational counters and latency percentiles
 server.js     Express server configuration and router endpoints
scripts/
 load-data.js  Dataset initialization script
 benchmark.js  Load testing suite capturing latencies, cache performance, and write reduction
 hash-demo.js  Interactive demonstration of consistent-hashing ring distribution
public/        Stateless client dashboard files (index.html, style.css, app.js)
docs/          In-depth technical overviews (ARCHITECTURE.md, PERFORMANCE.md)
```

## Performance

Refer to [docs/PERFORMANCE.md](docs/PERFORMANCE.md) to inspect recorded production latency profiles (p50, p95, p99), cache hit efficiencies, batch write reduction ratios, and structured visualizations of the consistent-hashing ring allocation.