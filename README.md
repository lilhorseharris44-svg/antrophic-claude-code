# antrophic-claude-code

## Robinhood Agentic Trading (MCP)

`.mcp.json` registers `robinhood-trading`, Robinhood's official Trading MCP
server, as a project-scoped MCP server for Claude Code.

### Connecting

No API key or manual setup is required beyond this config. In Claude Code,
inside this repo, run:

```
/mcp
```

Select `robinhood-trading` and complete the browser OAuth flow, then approve
the session from the Robinhood app (2FA). This links a dedicated **Robinhood
Agentic account** — separate from your main brokerage account — that Claude
can view and trade in. Your primary account is never touched.

### What the agent can do

Once connected, the available tools cover both equities and options:
portfolio and position lookups, live quotes and options chains, watchlists,
market scans, and placing/managing equity and single-leg option orders.

### Safety notes

- Fund the Agentic account with only the amount you want an AI agent to be
  able to trade with.
- The OAuth session can be revoked at any time from the Robinhood app or via
  `/mcp` in Claude Code.
- Nothing in this repo stores credentials — authentication lives entirely in
  Robinhood's OAuth session, not in this repo or your shell environment.
