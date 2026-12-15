# Site audit

The site audit crawls the brand's own website and reports technical issues with the pages, visits and AI citations they touch. It reads the website; it never changes it.

## Capacity

- A whole-site audit and a one-page audit use plan capacity, never credits: whole-site audits a month and one-page audits a day for each brand.
- `get_site_audit` shows `limits.auditsLeft`. Say that number before you start a run.
- A refusal spends nothing: `cap_reached` comes with `resetsAt`; `conflict` means another run of the brand is open.
- Only the brand's own domain can be audited.

## Run one

1. `get_site_audit`: read the newest completed audit and the audits left.
2. Say what the run uses, and wait for a yes.
3. `start_site_audit_run` with `scope: "site"` (or `scope: "page"` and the `url`) and an `idempotencyKey`. It answers `202` with the run.
4. Poll `get_site_audit_run` every 30 seconds until `status` is `completed`, `failed` or `capped`. A whole-site crawl takes minutes. With the CLI, `notou site-audit-runs start --scope site --wait` waits for you.
5. Read the issues: `get_site_audit` for a whole-site audit, `get_site_audit_run` for a one-page run, `list_site_audit_page_findings` for each page.

## Report it

Group issues by severity. For each, name the pages and the visits and citations they touch, from the audit's own numbers. Say that the person, or their developer, makes the fix.
