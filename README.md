# free-web-search

[![npm](https://img.shields.io/npm/v/free-web-search)](https://www.npmjs.com/package/free-web-search)
[![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![engines](https://img.shields.io/badge/keyless%20engines-25-blue)](https://github.com/terry2010/free-search-core)
[![llms.txt](https://img.shields.io/badge/llms.txt-agent--readable-purple)](llms.txt)


Free web search in your terminal — keyless multi-engine search with automatic fallback across 25 engines. Also serves as a stdio MCP server via `--mcp`.

Part of the [free-search](https://github.com/terry2010/free-search) family — the same keyless multi-engine engine chain, packaged under this name.

> **AI agents**: see [llms-install.md](llms-install.md) for install + MCP configuration instructions.

## Install

```bash
npm install -g free-web-search
```

Or one-off without installing: `npx free-web-search "query"`. Requires Node.js >= 20.

## Use

```bash
free-web-search "your query"              # fallback-chain search
free-web-search "your query" --all        # parallel fan-out, consensus-ranked
free-web-search "your query" --engine bing
free-web-search --test                    # probe every engine's health right now
free-web-search --engines                 # list engine ids
free-web-search --mcp                     # run as stdio MCP server
free-web-search --fetch <url>             # fetch a page, get clean markdown (--max-chars N to cap)
```

## MCP mode

`free-web-search --mcp` exposes the `free_*` series — `free_search` / `free_fetch` / `free_search_test` (env-overridable via `FS_TOOL_*`). Wire names and a host config example are in [llms.txt](llms.txt#mcp-mode---mcp); for AI hosts prefer `@free-search/mcp`, the canonical shell every family plugin wraps.

## Why it exists

- **Zero API keys, zero accounts** — every engine in the chain is free and anonymous
- **Failure-aware fallback** — soft-blocked or rate-limited engines cool down automatically, the chain reorders itself
- **25 engines** — Bing, DuckDuckGo, Baidu-family, independent indexes and more
- **Consensus fan-out** — `--all` queries engines in parallel and ranks URLs seen by multiple engines higher
- **Proxy-friendly** — honors `HTTP_PROXY`/`HTTPS_PROXY`/`NO_PROXY` (including lowercase)
- **Debuggable** — `npx -y @free-search/mcp log on` writes a local JSONL evidence log (off by default, one toggle covers every family entry point)

## Which package should I install?

Four CLI packages share this engine chain:

- **This package** → the `free-web-search` command — unique in the family, zero collisions — with `free_*` tool names in `--mcp` mode.
- **`free-search-cli` / `free-search`** → the `free-search` command (true twins — whichever installs last wins on PATH, same behavior). Beware `free-mcp-search` also claims that bin but is MCP-server-first.
- **`@websearch/cli` (`websearch`)** → `web_*` tool names in `--mcp` mode.
- **Dedicated MCP shell** → `@free-search/mcp` (canonical).

## Family

- [free-search](https://www.npmjs.com/package/free-search) — flagship CLI + MCP server
- [free-search-cli](https://www.npmjs.com/package/free-search-cli) — CLI twin (`free-search` bin)
- [@websearch/cli](https://www.npmjs.com/package/@websearch/cli) — `websearch` CLI + `web_*` names
- [@free-search/mcp](https://www.npmjs.com/package/@free-search/mcp) — canonical MCP shell (all host plugins wrap it)
- [free-search-core](https://www.npmjs.com/package/free-search-core) — the engine chain library everything here is built on
- [claude-free-search](https://github.com/terry2010/claude-free-search) — flagship host plugin (Claude Code + Codex/Grok marketplaces); siblings cover Cline, Copilot, Cursor, Junie, Vibe
- [kilo-free-search](https://www.npmjs.com/package/kilo-free-search) · [opencode-free-search](https://www.npmjs.com/package/opencode-free-search) · [pi-free-search](https://www.npmjs.com/package/pi-free-search) — native in-process plugins

## License

MIT
