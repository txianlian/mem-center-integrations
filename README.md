# Mem.Center MCP client integrations

Use your saved memories across AI tools. The hosted MCP server exposes **search_memories** and **build_context** with read-only OAuth access.

- MCP URL: https://mem.center/mcp
- Transport: Streamable HTTP
- OAuth scope: memories:read (discovery and Dynamic Client Registration supported)
- Active Mem.Center Pro membership required. Tool results are shared with the client you authorize.
- No local service, credentials, hooks, write/delete tools, or automatic conversation sync in this package.
- Setup: https://mem.center/developers/mcp
- Review/revoke access: https://mem.center/app/connections
- Plans: https://mem.center/pricing
- Privacy: https://mem.center/developers/mcp/privacy · Terms: https://mem.center/developers/mcp/terms
- Support: support@willgo.tech

## Claude Code

For the plugin and bundled skill:

```sh
claude plugin marketplace add txianlian/mem-center-integrations
claude plugin install mem-center@mem-center
```

Restart Claude Code, run `/mcp`, select the installed Mem.Center server, and complete browser OAuth. Plugin tool names may have a plugin prefix. Avoid adding the direct MCP entry as well as the plugin, to prevent duplicate servers.

For MCP only:

```sh
claude mcp add --transport http --scope user mem-center https://mem.center/mcp
```

Source: https://code.claude.com/docs/en/plugins/publish and https://code.claude.com/docs/en/mcp

## ChatGPT

Open https://chatgpt.com/plugins → + → Add custom MCP server. Name it Mem.Center, enter https://mem.center/mcp, choose OAuth, and create/install the plugin. Sign in to the intended Mem.Center account and approve memories:read. Use @ in a new chat to enable the plugin and test both tools. Account/workspace availability varies.

The `chatgpt.zip` release asset is for developer upload to https://platform.openai.com/plugins (With MCP), not an end-user installation shortcut. Public directory review is separate from custom connection. Review material is in `review/`; dedicated reviewer credentials and a recording are not included.

Sources: https://developers.openai.com/plugins/build/plugins and https://developers.openai.com/plugins/deploy/submission

## Gemini CLI

```sh
gemini extensions install https://github.com/txianlian/mem-center-integrations
```

Restart Gemini CLI; run `/mcp auth mem-center`, then `/mcp list` and test the tools. This root gemini-extension.json configures Streamable HTTP using `type: "http"` and `url`. Antigravity uses a separate serverUrl format.

Source: https://geminicli.com/docs/extensions/reference/

## Gemini Apps (web/mobile)

In Gemini web settings, open Personal intelligence → Connected Apps (https://gemini.google.com/customize/connectors) and add a custom connected app with the MCP URL. Complete Mem.Center OAuth and enable it for a test prompt. This is separate from installing the Gemini CLI extension. The current personal-account rollout requires age 18+, US availability, English, and Keep Activity enabled; work/school accounts are not currently eligible for this custom-app path. Do not change account region or bypass availability controls.

Public consumer distribution uses https://connected.google.com/console and requires developer access, domain verification, test access and review. `review/google-connected-app.json` contains form values, not an importable manifest.

Sources: https://support.google.com/gemini/answer/17209137 and https://developers.google.com/connected-apps/gpc/perform-the-steps

## Google Antigravity

Download and extract antigravity.zip, then:

```sh
agy plugin validate --strict ./mem-center
agy plugin install ./mem-center
```

The extracted directory should be named mem-center. In Antigravity, open `/mcp` and choose Authenticate for Mem.Center, then test both tools. For MCP only, merge `mcp_config.json` into the existing configuration using the path shown by the app's MCP manager. In the IDE: agent panel … → MCP Servers → Manage MCP Servers → View raw config; add the mem-center entry without removing existing servers. Refresh and authorize.

CLI alternative: `agy mcp add --type http mem-center https://mem.center/mcp` then `/mcp` → Authenticate. The CLI global file is ~/.gemini/config/mcp_config.json; the IDE path may differ, so use its own UI.

Public Marketplace intake is separate from local installation. No published Marketplace listing is claimed.

Sources: https://antigravity.google/docs/mcp/ and https://antigravity.google/docs/build-plugins/

## Grok

Open https://grok.com/connectors → New Connector → Custom. Set Name to Mem.Center, URL to https://mem.center/mcp, and use OAuth. Complete Mem.Center login and read-only consent. Enable the connector in the Grok conversation and test the actual calls. Organization accounts may need admin enablement. No public catalog listing is claimed.

Source: https://docs.grok.com/grok/connectors

## Grok Bot

In the Grok Bot desktop app: Connect apps → Add a custom connector → Name: Mem.Center → Type: Remote HTTPS → Server URL: https://mem.center/mcp → Add plugin. Use OAuth discovery/DCR; leave static credentials empty. Complete Authenticate/Authorize and verify it appears Installed and connected. Attach it with @ in a task and test both tools.

Connections are account-wide and may be available to other Bots on the same account. Grok and Grok Bot connections are configured separately. A custom connector has no public install link. To use the reusable workflow, ask the Bot to save the instructions in skills/memory-recall/SKILL.md as a private skill; do not ask it to publish or schedule tasks automatically.

Sources: https://docs.grok.com/grok-bot/computer-and-apps and https://docs.grok.com/grok-bot/mcp

## Acceptance in each client

1. Save a synthetic note in Mem.Center: title `Weekly report deadline`, content `Submit the weekly report every Friday before 17:00. Include progress, blockers and next-week plans.`
2. Ask: `Use Mem.Center to find my weekly report deadline.` Inspect the actual search_memories call and returned evidence.
3. Ask: `Use Mem.Center to prepare background for my weekly report.` Inspect build_context and its citations.
4. Check that the selected account's memories are returned, no unsupported save/delete is claimed, and disconnect/revoke stops subsequent calls.

An installed plugin or a green connected status alone is not an end-to-end retrieval test. Package/schema checks and server protocol tests do not certify every client account.

## Troubleshooting

- 401: use the client's authentication flow again.
- 403 / PRO_REQUIRED: verify Pro on the authorizing Mem.Center account.
- 429: wait before retrying. MCP/API requests share a 30 requests/account/minute limit, including initialization and discovery.
- Empty search: verify the account and saved memories. This connection does not import the current AI conversation.
- Semantic search requires separate consent and indexing in Mem.Center; default to semantic: false.
- Preserve existing configuration. Do not put credentials in this package or commit client token stores.

## Tool inputs

- search_memories: query (required, 1–2048 characters); semantic (boolean, default false).
- build_context: task (required, 1–2000 characters); budget (quick | standard | deep, default standard); ids (optional, up to 20 memory IDs, each at most 200 characters); semantic (boolean, default false).

Semantic retrieval requires separately enabling and consenting to semantic indexing in Mem.Center.
