# Nodstack MCP server

Run `pnpm install --frozen-lockfile` with Node 26 and pnpm 11. Configure your stdio client to launch `node /absolute/path/mcp-server/main.ts "Agent name"` alongside the [paired connector](https://github.com/nodstack/connector). Exposes `request_decision` and `decision_preferences`. Both are advisory, not permission enforcement. [Configuration and privacy](https://github.com/nodstack/docs).
