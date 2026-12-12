# Installing free-web-search

Keyless multi-engine web search CLI — 25 free engines, zero API keys, no accounts.

## Install

```bash
npm install -g free-web-search
```

Or run one-off without installing: `npx free-web-search "query"`. Requires Node.js >= 20.

The command name `free-web-search` is **unique in the family — no collisions**. (The contested `free-search` bin is a different story: `free-search-cli` and flagship `free-search` are true twins, while `free-mcp-search` claims it but is MCP-server-first — see those repos' docs if you hit that.)

## Use

```bash
free-web-search "your query"              # fallback-chain search
free-web-search "your query" --all        # parallel fan-out, consensus-ranked
free-web-search "your query" --engine bing # pin one engine
free-web-search --test                    # probe every engine's health
free-web-search --engines                 # list engine ids
free-web-search --fetch <url>             # page → clean markdown
free-web-search --mcp                     # stdio MCP server
```

## MCP mode

`free-web-search --mcp` exposes `free_search` / `free_fetch` / `free_search_test` (the `free_*` series; wire names overridable via `FS_TOOL_SEARCH`/`FS_TOOL_FETCH`/`FS_TOOL_PROBE`).

```json
{ "mcpServers": { "free-web-search": { "command": "npx", "args": ["-y", "free-web-search", "--mcp"] } } }
```

For AI hosts, prefer `@free-search/mcp` (canonical shell every family plugin wraps) — `--mcp` mode is the zero-extra-install alternative when the CLI is already present.

## Not the right fit? Pick the right family member

- **`free-search` command name** → `free-search-cli` or flagship `free-search` (true twins)
- **`websearch` command / `web_*` tool names** → `@websearch/cli`
- **Dedicated MCP shell** → `@free-search/mcp` (canonical) or `@websearch/mcp`
- **Host plugins** → claude-free-search (Claude Code/Codex/Grok), cline/copilot/junie/cursor/vibe repos, kilo/opencode/pi native plugins
- **Embedding in your own app** → `free-search-core` is the engine library

## Troubleshooting

- **Proxy networks (CN-style)**: engine traffic honors `HTTP_PROXY`/`HTTPS_PROXY`/`NO_PROXY` including lowercase — no extra config
- **All engines failing**: run `free-web-search --test` to see per-engine failure classes (quota/bot-wall/region)
- **Want debug evidence**: `npx -y @free-search/mcp log on` or `{"debugLog": true}` in `~/.free-search/config.json` — one toggle covers every family entry point
