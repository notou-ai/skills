# Errors and what to do next

Every error body has `error` (the message), `code`, `status`, `hint` (the next step), `docs` and `requestId`, and sometimes `next` (an operation, a URL or a CLI command, with `when`). Do what `hint` and `next` say. Quote `requestId` when the person contacts support.

## Contents

- Codes
- CLI exit codes

## Codes

| Code                          | Status | What to do                                                                                 |
| ----------------------------- | ------ | ------------------------------------------------------------------------------------------ |
| `unauthorized`                | 401    | No credential. Set `NOTOU_API_KEY` or run `notou login`                                    |
| `invalid_api_key`             | 401    | The key is wrong, or it belongs to another workspace. Ask the person for the right key     |
| `expired_api_key`             | 401    | Keys expire one year after they are made. The person makes a new one                       |
| `revoked_grant`               | 401    | A member revoked this app. Connect it again                                                |
| `insufficient_scope`          | 403    | Ask for a key with `requiredScope`. Do not look for another route                          |
| `role_permission_denied`      | 403    | The member behind the key cannot do this. An owner or admin can                            |
| `not_available_through_api`   | 403    | An app-only route. Use a public operation from `/openapi.json`                             |
| `human_approval_required`     | 403    | A person approves in the app: give them `approvalUrl` and stop                             |
| `human_confirmation_required` | 403    | A person confirms in the app: give them `confirmUrl` and stop                              |
| `plan_required`               | 402    | The plan has no API access, or no API writes. Tell the person                              |
| `not_found`                   | 404    | Check the id: list the resources first                                                     |
| `validation_error`            | 400    | Fix each value that `fields` names, then send the request again                            |
| `conflict`                    | 409    | Read the resource again, then retry once                                                   |
| `precondition_failed`         | 412    | Read it again for the current `ETag`, then retry with `If-Match`                           |
| `idempotency_key_required`    | 400    | Send an idempotency key (16 to 128 visible ASCII characters)                               |
| `idempotency_key_reused`      | 409    | A different request used this key. Use a new key for a new write                           |
| `idempotency_in_progress`     | 409    | The first request still runs. Wait a few seconds, retry with the same key                  |
| `rate_limited`                | 429    | Wait `retryAfter` seconds, then retry                                                      |
| `capacity_reached`            | 402    | The plan is full (prompts, competitors, brands). Remove one, or the owner changes the plan |
| `cap_reached`                 | 402    | A monthly cap is used. It resets at `resetsAt`                                             |
| `credits_exhausted`           | 402    | The workspace has no AI credits left. An owner adds credits                                |
| `credit_limit_reached`        | 403    | This key's monthly credit limit is used. A person raises it in Settings › API keys         |
| `allowance_exhausted`         | 402    | The Content allowance is used for this period                                              |
| `seats_reached`               | 402    | No free seat. The API never buys one                                                       |
| `website_required`            | 409    | The brand has no website. Add it first (`notou-brand-profile`)                             |
| `integration_required`        | 409    | A person connects the integration: give them `connectUrl`                                  |
| `method_not_allowed`          | 405    | Use a method from the `Allow` header                                                       |
| `internal_error`              | 500    | Retry later. If it stays, report the `requestId`                                           |
| `service_unavailable`         | 503    | Retry after `retryAfter` seconds, with the same idempotency key                            |

At a limit code (`capacity_reached`, `cap_reached`, `credits_exhausted`, `credit_limit_reached`, `allowance_exhausted`), stop and tell the person. Never retry it in a loop.

## CLI exit codes

| Exit | Meaning                                                              |
| ---- | -------------------------------------------------------------------- |
| 0    | The command worked                                                   |
| 1    | The API failed (5xx), or sent an answer the CLI cannot read          |
| 2    | A flag or argument is wrong or missing, or `validation_error`        |
| 3    | No credential, or the key or token is not valid                      |
| 4    | Not found                                                            |
| 5    | A plan limit: no API on the plan, a cap, credits, allowance or seats |
| 6    | Refused: scope, role or person only                                  |
| 7    | Conflict, or a reused idempotency key                                |
| 8    | Rate limited: wait `retryAfter` seconds                              |
| 9    | No answer from the API, or `--wait-timeout` passed                   |
