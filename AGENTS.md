# slack-mcp-server AGENTS.md

## What it is

A local MCP (Model Context Protocol) server that exposes Slack workspace
operations as tools. Fork of
[korotovsky/slack-mcp-server](https://github.com/korotovsky/slack-mcp-server)
(go.mod module path retained as `github.com/korotovsky/slack-mcp-server`).
Supports Stdio, SSE, and HTTP transports. Operates in stealth mode (browser
session tokens) or OAuth mode (user/bot tokens).

## Where it's used

Run locally on the MCP host machine. Not deployed in the cluster. Wired into
Claude Code (or another MCP client) via the local MCP config pointing at the
compiled binary.

## MCP surface

**Read tools** (always registered):

| Tool | What it does |
|---|---|
| `conversations_history` | Fetch channel/DM messages; supports date-range or count limits + pagination |
| `conversations_replies` | Fetch a thread by channel + `thread_ts` |
| `conversations_search_messages` | Search messages across channels/DMs with filters |
| `conversations_unreads` | Get unread messages across all channels (prioritised DMs > partner > internal) |
| `channels_list` | List channels by type (public, private, im, mpim) |
| `channels_me` | List channels the authenticated user belongs to |
| `users_search` | Search users by name/email/display name |
| `usergroups_list` | List workspace user groups |
| `usergroups_me` | List/join/leave user groups you are a member of |
| `saved_list` | List Slack "Save for Later" items (browser tokens only) |

**Write tools** (disabled by default, require env opt-in):

| Tool | Enable via |
|---|---|
| `conversations_add_message` | `SLACK_MCP_ADD_MESSAGE_TOOL` |
| `reactions_add` | `SLACK_MCP_REACTION_TOOL` |
| `reactions_remove` | `SLACK_MCP_REACTION_TOOL` |
| `conversations_mark` | `SLACK_MCP_MARK_TOOL` |
| `attachment_get_data` | `SLACK_MCP_ATTACHMENT_TOOL` |
| `saved_update` | (browser tokens only) |
| `saved_clear_completed` | (browser tokens only) |
| `usergroups_create` | (OAuth scopes required) |
| `usergroups_update` | (OAuth scopes required) |
| `usergroups_users_update` | (OAuth scopes required) |

**MCP resources:**

- `slack://<workspace>/channels` - CSV directory of all channels
- `slack://<workspace>/users` - CSV directory of all users

Use `SLACK_MCP_ENABLED_TOOLS` (comma-separated) to restrict which tools are
registered. Write tools listed there are enabled without channel restrictions.

## How it works

**Transport:** Stdio (default), SSE, or HTTP. Chosen via `--transport` flag.
SSE/HTTP listen on `SLACK_MCP_HOST:SLACK_MCP_PORT` (default `127.0.0.1:13080`).
Optional bearer auth for SSE/HTTP via `SLACK_MCP_API_KEY`.

**Slack auth (two modes):**

- Stealth (browser session): `SLACK_MCP_XOXC_TOKEN` + `SLACK_MCP_XOXD_TOKEN`.
  Full API access including search and saved items. Requires periodic token refresh.
- OAuth: `SLACK_MCP_XOXP_TOKEN` (user) or `SLACK_MCP_XOXB_TOKEN` (bot). Bot
  tokens cannot use search and are limited to channels the bot was invited to.

**Caching:** Users and channels are cached to disk (platform-specific paths
under `Library/Caches` on macOS). Without both caches, `channels_list` is
non-functional and `#name`/`@mention` lookups fail.

## Code map

```
cmd/slack-mcp-server/   Entry point. Flag parsing, transport selection, logger setup.
pkg/
  server/               MCP server setup, tool registration, tool-name constants,
                        write-tool opt-in gate, SSE/HTTP auth middleware.
    auth/               Bearer token authentication for SSE/HTTP transports.
  handler/              Tool handler implementations:
    conversations.go    history, replies, add_message, search, unreads, mark
    channels.go         channels_list, channels_me
    usergroups.go       usergroups_* tools
    saved.go            saved_list, saved_update, saved_clear_completed
  provider/             Slack API client construction, cache management,
    api.go              standard slack-go client + edge API wrappers
    edge/               Undocumented Slack edge APIs (unreads, saved items)
  transport/            Custom HTTP transport with TLS fingerprinting (utls),
                        proxy support, HTTPToolkit CA injection for debugging.
  text/                 Message formatting utilities.
  limiter/              Rate limiting.
  version/              Build version info.
```

## Config / run

```sh
# Required (one of):
SLACK_MCP_XOXC_TOKEN=xoxc-...    # browser token
SLACK_MCP_XOXD_TOKEN=xoxd-...    # browser cookie (paired with xoxc)
# or
SLACK_MCP_XOXP_TOKEN=xoxp-...    # user OAuth token
# or
SLACK_MCP_XOXB_TOKEN=xoxb-...    # bot token

# Opt-in write tools:
SLACK_MCP_ADD_MESSAGE_TOOL=true           # or comma-separated channel IDs
SLACK_MCP_REACTION_TOOL=true
SLACK_MCP_MARK_TOOL=true
SLACK_MCP_ATTACHMENT_TOOL=true

# Transport (optional):
SLACK_MCP_HOST=127.0.0.1
SLACK_MCP_PORT=13080
SLACK_MCP_API_KEY=secret           # bearer auth for SSE/HTTP
```

Build and run:

```sh
make build
./build/slack-mcp-server --transport stdio
```

Claude Code MCP config example (`~/.claude/mcp.json`):

```json
{
  "mcpServers": {
    "slack": {
      "command": "/path/to/slack-mcp-server/build/slack-mcp-server",
      "args": ["--transport", "stdio"],
      "env": {
        "SLACK_MCP_XOXC_TOKEN": "xoxc-...",
        "SLACK_MCP_XOXD_TOKEN": "xoxd-..."
      }
    }
  }
}
```

Debug:

```sh
npx @modelcontextprotocol/inspector go run cmd/slack-mcp-server/main.go --transport stdio
tail -f ~/Library/Logs/Claude/mcp*.log
```

## Gotchas

- Bot tokens (`xoxb-*`) cannot use `conversations_search_messages` (Slack API
  restriction) and are limited to channels the bot was invited to.
- Browser tokens (`xoxc`/`xoxd`) expire and must be refreshed periodically by
  re-extracting them from a logged-in Slack browser session.
- Without both users + channels cache files, `channels_list` is non-functional
  and `#channel-name`/`@username` shorthand resolution fails in all tools.
- Write tools are registered (and visible to LLMs) only when the corresponding
  env var is set or the tool name appears in `SLACK_MCP_ENABLED_TOOLS`. Set
  `SLACK_MCP_ADD_MESSAGE_TOOL` to a comma-separated channel allowlist (not just
  `true`) to limit posting scope.
- `saved_list`, `saved_update`, and `saved_clear_completed` require browser
  session tokens; they will not work with OAuth or bot tokens.
- The module path in `go.mod` is still `github.com/korotovsky/slack-mcp-server`
  (upstream). Internal imports use that path; do not rename it.
