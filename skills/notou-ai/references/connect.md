# Connect an agent to Notou AI

The person needs a plan with API access (Growth and up) and either a sign-in or a private API key (`vnt_sk_…`) from Settings › API keys. A key works in one workspace only. Its scopes decide what the agent can see and do.

## Contents

- The MCP server
- The CLI
- The REST API and the SDK
- Keys and scopes

## The MCP server

The URL is `https://notou.ai/v1/mcp/<workspace-slug>`. Settings › Agents & MCP shows the slug and a copy-ready line for each client. For Claude Code:

```bash
claude mcp add --transport http notou https://notou.ai/v1/mcp/<workspace-slug> \
  --header "Authorization: Bearer $NOTOU_API_KEY"
```

- The default tool list holds the core tools. Add areas with `?toolsets=<area>[,<area>]`, or `?toolsets=all`. Areas: `actions`, `analytics`, `api_keys`, `billing`, `brands`, `content`, `reports`, `research`, `visibility`, `workspace`.
- Every operation is also reachable with `list_operations` and `call_operation`, whatever the toolsets.
- A client that signs in with OAuth instead of a key gets read scopes only. Writes need a key with write scopes.
- A client that runs only local (stdio) servers can use the CLI as a bridge: `notou mcp --workspace <workspace-slug>`. Test it with `notou mcp --check --json`.

## The CLI

Install it with `npm install -g @notou.ai/cli`, or run it with `npx @notou.ai/cli`.

- With a person at the screen: `notou login --workspace <workspace-slug>` opens the browser. With `--json`, the sign-in URL is written on stderr: show it to the person.
- Without a person (CI, a script), with the key in `NOTOU_API_KEY`:

```bash
printf %s "$NOTOU_API_KEY" | notou login --key - --workspace <workspace-slug>
```

- Check with `notou whoami --json`; fix with `notou doctor --json`.
- Every command takes `--json` (an envelope on stdout, messages on stderr) and never prompts when `CI` is set. A command that removes something needs `--yes`.
- `notou api GET /v1/<path>` calls any path with the same key and error handling. Use it to read. Never use it to get around a refusal.

## The REST API and the SDK

The contract is `https://notou.ai/openapi.json`. Send the key as `Authorization: Bearer $NOTOU_API_KEY`. For code, use `@notou.ai/sdk/api` (the `notou-api-client` skill).

## Keys and scopes

- Scopes are `<area>:read` and `<area>:write`; write includes read.
- A key never has more power than the member who made it. Content Agent work needs a key whose maker is an owner or an admin.
- Keep the key in an environment variable or in the client's secret settings. Never in a file in the repository, a prompt or the chat.
