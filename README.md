# Nodstack MCP server

Clone [sdk-typescript](https://github.com/nodstack/sdk-typescript) alongside this checkout as `../sdk-typescript`. With Node 26 and pnpm 11 run `pnpm --dir ../sdk-typescript install --frozen-lockfile` and `pnpm install --frozen-lockfile`. Configure your stdio client to launch `node /absolute/path/mcp-server/main.ts "Agent name"` alongside the [paired connector](https://github.com/nodstack/connector). Exposes `request_decision` and `decision_preferences`. Both are advisory, not permission enforcement. [Configuration and privacy](https://github.com/nodstack/docs).
