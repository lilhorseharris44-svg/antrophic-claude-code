# antrophic-claude-code

## MCP servers

`.mcp.json` registers `robinhood-trading`, an HTTP MCP server for Robinhood trading automation.

Before using it, set the `ROBINHOOD_API_KEY` environment variable to your Robinhood API key:

```sh
export ROBINHOOD_API_KEY=your-key-here
```

Then run `/mcp` in Claude Code to connect. Never commit the key itself to this repo.
