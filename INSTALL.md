# Connect Qreate by hand

| Field | Value |
| :-- | :-- |
| Name | Qreate |
| Address | `https://mcp.qreate.gg/mcp` |
| Type | Streamable HTTP |
| Sign-in | OAuth, with your Discord account |

## Claude Code

```sh
claude mcp add-json qreate '{"type":"http","url":"https://mcp.qreate.gg/mcp"}'
```

Open Claude Code, run `/mcp`, choose Qreate and sign in. For a project file, merge [examples/claude-code.mcp.json](examples/claude-code.mcp.json) into `.mcp.json`.

## Claude on the web and desktop

The [plugin](https://claude.ai/customize/plugins/id/a9c90729-0915-4e73-acb6-fd540b3b98d1%40anthropic-plugin-directory?via=directory) brings the connection and eight skills in one step. For the connection alone, add a custom connector named **Qreate** with the address above.

## ChatGPT

Install [Qreate](https://chatgpt.com/plugins/plugin_asdk_app_6ac677f012488191b8e08875009076df), start a chat, type `@` and choose Qreate.

## Cursor

[Add Qreate to Cursor](https://cursor.com/link/mcp/install?name=qreate&config=eyJ1cmwiOiJodHRwczovL21jcC5xcmVhdGUuZ2cvbWNwIn0%3D), or merge [examples/cursor.mcp.json](examples/cursor.mcp.json) into your MCP configuration.

## For AI agents

1. Keep the person's other MCP entries, and reuse an existing Qreate connection.
2. Leave sign-in and consent to the person. Passwords and tokens stay out of the chat.
3. After sign-in, list the servers. Setup ends there; changes to a server start with the person's request.

## If something is missing

- **A server:** check that you administer it and that the Qreate bot is on it.
- **A tool:** refresh the connection and start a new chat.
- Anything else: [support](https://qreate.gg/support) or [our Discord](https://discord.gg/qreate).
