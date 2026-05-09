# MCP server for B2B intelligence.

MCP server for B2B intelligence. URL resolution, page discovery, structured fact extraction over one intelligence spine. Works in Claude Desktop, Cursor, Windsurf, or any MCP-capable runtime. Agent-callable. Pay per call. No seats.

ElevList ships three independent stdio MCP servers — `m1-mcp-server` (URL resolution), `m2-mcp-server` (page discovery), and `m3-mcp-server` (structured fact extraction) — each installable via `npx` and configurable in any MCP-capable runtime.

## Install

> **Note**: replace `<version>` with the GA tag once `@elevlist/m{1,2,3}-mcp-server` are published to npm. Tracking issue: pre-launch publish gate (D-9 = 2026-05-24).

### M1 — URL resolution

```bash
npx -y @elevlist/m1-mcp-server@<version>
```

### M2 — page discovery

```bash
npx -y @elevlist/m2-mcp-server@<version>
```

### M3 — structured fact extraction

```bash
npx -y @elevlist/m3-mcp-server@<version>
```

## Tools

### M1 — URL resolution (`@elevlist/m1-mcp-server`)

| Tool | Description |
| --- | --- |
| `m1.resolve` | Resolve a domain or URL through the canonical ElevList M1 URL-resolution pipeline. |

### M2 — page discovery (`@elevlist/m2-mcp-server`)

| Tool | Description |
| --- | --- |
| `m2.discover` | Discover, filter, and classify useful pages for a domain through the ElevList M2 HTTP API. |

### M3 — structured fact extraction (`@elevlist/m3-mcp-server`)

| Tool | Description |
| --- | --- |
| `m3.scrape` | Scrape one URL through the ElevList M3 HTTP API. |

## Configure in your runtime

Each server speaks stdio and is registered like any other MCP server.

### Claude Desktop

Add to `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "elevlist-m1": {
      "command": "npx",
      "args": ["-y", "@elevlist/m1-mcp-server@<version>"]
    },
    "elevlist-m2": {
      "command": "npx",
      "args": ["-y", "@elevlist/m2-mcp-server@<version>"]
    },
    "elevlist-m3": {
      "command": "npx",
      "args": ["-y", "@elevlist/m3-mcp-server@<version>"]
    }
  }
}
```

### Cursor / Windsurf / other MCP-capable runtimes

Use the runtime's MCP server configuration. The command is `npx`, arguments are `-y @elevlist/m{1,2,3}-mcp-server@<version>`.

## Pay per call. No seats.

ElevList prices on the call, not the seat. Agents pay only for what they actually resolve, discover, or extract — no per-developer licence, no minimum commitment, no contract gate.

## License

MIT — see [LICENCE](./LICENCE).

## Contributing

This repository is documentation-only; the engine source lives in a separate private repository. See [CONTRIBUTING.md](./CONTRIBUTING.md).

## Links

- Website: <https://elevlist.com>
- Issues: <https://github.com/elevlist-hq/elevlist/issues>
