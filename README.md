# Nodstack MCP server

Lets any MCP client that supports local stdio servers ask you a question through [Nodstack](https://github.com/nodstack) and wait for your answer.

> [!NOTE]
> Early development. Both tools are advisory. They do not intercept other tools or enforce permissions.

## Tools

| Tool | What it does |
| --- | --- |
| `request_decision` | Asks a question, with 2–8 options or as free text, and returns the answer |
| `decision_preferences` | Returns the preferences you explicitly shared on this paired host |

## Install

You need Node 26, pnpm 11 and a paired, running [connector](https://github.com/nodstack/connector). The SDK must sit next to this checkout.

```sh
git clone https://github.com/nodstack/sdk-typescript.git
git clone https://github.com/nodstack/mcp-server.git
pnpm --dir sdk-typescript install --frozen-lockfile
pnpm --dir mcp-server install --frozen-lockfile
```

## Configure your client

```json
{
  "mcpServers": {
    "nodstack": {
      "command": "/absolute/path/to/node",
      "args": ["/absolute/path/mcp-server/main.ts", "My agent"]
    }
  }
}
```

The last argument is the agent name shown in Nodstack. Set the client's tool timeout to more than 240 seconds, so there is time to answer.

## Documentation

[Configuration, privacy and security limits](https://github.com/nodstack/docs)

## License

[MIT](LICENSE)
