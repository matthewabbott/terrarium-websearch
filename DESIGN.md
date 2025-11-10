# terrarium-websearch Design Notes

## Purpose
Provide a single HTTP service that every Terra harness can call for web search results. The service abstracts away whichever upstream provider we use (searxng, Brave Search, SerpAPI, etc.) and returns a compact JSON payload optimized for LLM tool usage.

For now, the service will be called directly by harness tool executors (e.g., terrarium-irc → search service). In the MCP future it will operate as its own MCP server so `terrarium-agent` can talk to it without going through a harness.

## Requirements
- **Single Endpoint**: `GET /search?q=<query>&num=<n>` returning JSON `{ results: [ { title, url, snippet } ] }`.
- **Provider Adapters**: pluggable downstreams so we can swap APIs without changing harness code.
- **Rate Limiting**: optional per-harness quotas; configurable via API keys.
- **Caching**: short-lived cache (e.g., 5–15 min) to avoid hammering upstream for repeated queries.
- **Logging/Tracing**: structured logs for query, provider latency, and error codes.
- **Configurable Fields**: ability to include additional metadata (favicon, published date) if available, but default response should stay succinct (<1 KB).

## High-Level Architecture
```
terrarium-irc  ─┐
terrarium-web ─┼──>  Websearch Service  ──> Provider Adapter ──> Upstream API
future harness ─┘
```

### Modules
1. **HTTP API** (FastAPI or Flask)
   - Validates query params, enforces auth, dispatches to adapter.
2. **Adapters**
   - `searx_adapter`, `brave_adapter`, etc. Each implements `search(query, num) -> List[Result]`.
3. **Cache Layer**
   - Simple Redis/LRU in memory or disk cache.
4. **Config**
   - `.env`/YAML for provider credentials, rate limits, default result count, allowlist of harness API keys.

## Data Model
```json
{
  "query": "python asyncio tutorial",
  "provider": "searx",
  "results": [
    {
      "title": "AsyncIO — Official Tutorial",
      "url": "https://docs.python.org/3/library/asyncio.html",
      "snippet": "asyncio is a library to write concurrent code with the async/await syntax..."
    }
  ],
  "cached": false,
  "took_ms": 420
}
```

## Deployment Plan
1. Start as a standalone FastAPI app with uvicorn/gunicorn + systemd service.
2. Expose `SEARCH_API_URL` and `SEARCH_API_KEY` for harnesses/agents to call.
3. Later, add MCP server mode:
   - Implement `search_web` in MCP schema.
   - Register with `terrarium-agent` so the agent can invoke it directly.

## Future Enhancements
- Support streaming search results (emit partial chunks when upstream streams).
- Add summarization option (e.g., call an LLM to condense top results).
- Telemetry dashboard for query volume and error rates.
- Automatic provider failover (if Brave rate limit hit, fall back to searxng).
