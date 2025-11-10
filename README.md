# terrarium-websearch

Tool for allowing Terrarium agents to search the web.

## Current Focus

Until the MCP tool interface is available, the flow is:

```
terrarium-agent (LLM + tool planner)
        ↓
terrarium-irc (harness + tool executor)
        ↓
terrarium-websearch (calls upstream search provider)
```

Our immediate goal is to host a local SearxNG instance and expose it through this service (or directly to the harness). See `docs/searxng-deployment.md` for the deployment plan.
