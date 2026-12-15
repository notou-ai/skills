# Install checklist

This is the checklist of the docs page "Use with AI agents" (`https://notou.ai/docs/get-started/ai-agents.md`). The framework guide gives the code; this list is what to check after the change.

## Human analytics

- The browser script, or `@notou.ai/sdk/browser`, loads on every page from the root layout or the global template.
- It uses the publishable key, which starts with `vha_pk_`.
- Pageviews come from the script or the SDK, not from both.
- `@notou.ai/sdk`, if used, is pinned to the version range that the guide gives.

## AI crawler capture

- It runs on the server or edge, before any page renders.
- It leaves out API routes, static assets, images, favicons, `robots.txt` and sitemaps.
- It reads the server secret from a server environment variable.

## Keys

- No server secret (`vha_sk_`) is in client code, in a public environment variable (`NEXT_PUBLIC_`, `VITE_`, `PUBLIC_`, `NUXT_PUBLIC_`) or in a committed file.
- The example environment file (for example `.env.example`) names the variable with an empty value.
- No key is made up, and no masked preview (`vha_sk_••••`) is used as a value.

## Browser policy

- A Content-Security-Policy, if present, allows `https://notou.ai` in `script-src` and `connect-src`.

## Check

- `notou install check --key <publishable-key> --url <page-url>` passes for a page of the website.
- After the deploy, `get_onboarding_installation_status` shows `receiving_events` for each channel.

For each problem, report the file, the problem and the fix from the guide.
