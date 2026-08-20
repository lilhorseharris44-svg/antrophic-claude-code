# antrophic-claude-code

## MCP servers

`.mcp.json` registers `robinhood-trading`, an HTTP MCP server for Robinhood trading automation.

Before using it, set the `ROBINHOOD_API_KEY` environment variable to your Robinhood API key. Copy `.env.example` to `.env` (already gitignored) and fill in your key, or export it directly in your shell:

```sh
cp .env.example .env
# edit .env and set ROBINHOOD_API_KEY=<your-real-key>
```

Then run `/mcp` in Claude Code to connect. Never commit the key itself to this repo.
