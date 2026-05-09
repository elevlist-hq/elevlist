# Contributing

This repository is **documentation-only**. The ElevList engine source — the M1/M2/M3 MCP servers, HTTP APIs, and supporting infrastructure — lives in a separate, private repository. Pull requests against the engine source are not accepted here.

## What belongs here

- README and other public-facing documentation for the published `@elevlist/m{1,2,3}-mcp-server` npm packages.
- Examples and configuration recipes for using ElevList from Claude Desktop, Cursor, Windsurf, or any MCP-capable runtime.

## How to file an issue

If you hit a bug, find a documentation error, or want to request a feature, open an issue at <https://github.com/elevlist-hq/elevlist/issues>. Include:

- The MCP server (`m1`, `m2`, or `m3`) and version (`npm view @elevlist/m1-mcp-server version`).
- Your runtime (Claude Desktop, Cursor, Windsurf, …) and version.
- The minimal reproduction (input, expected output, actual output).

## License

By submitting documentation changes, you agree to license your contribution under the [MIT License](./LICENCE).

## Links

- Website: <https://elevlist.com>
