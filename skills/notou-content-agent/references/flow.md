# The Content Agent flow in full

## Contents

- 1. Opportunity
- 2. Research
- 3. Brief
- 4. Draft
- 5. Checks
- 6. Approval
- 7. After publication
- Jobs and their states

## 1. Opportunity

- `list_content_opportunities`: content gaps, newest first, with score and priority. A gap is a tracked prompt where answers name competitors and not the brand. From an action, `start_action_content` (`notou-actions`) finds or makes the opportunity.
- `get_content_opportunity`: the evidence and `currentVersion`.
- `list_content_opportunity_matches`: existing pages that may cover it. `list_content_opportunity_templates`: article templates.
- `review_content_opportunity`: `create`, `update` (one page), `consolidate` (two or more) or `investigate`, with rationale, buyer intent, strategic relevance and effort, `expectedVersion` and `inventoryReviewed: true`.
- `refresh_content_opportunities` finds new gaps. It is a data write.

## 2. Research

- `create_content_research_collection`: mode `standard` or `deep`, a spending cap `maxCostMicros`, `acceptLimits: true` and `opportunityVersion`. It spends nothing.
- Web searches: `quote_content_research_search`, then `start_content_research_search` with the `quoteHash`. CLI: `notou content research quote-search`, then `notou content research start-search --wait`.
- AI research: `quote_content_ai_research`, then `start_content_ai_research`. Read it with `get_content_ai_research`. If the evidence says `capture_pending`, `collect_content_ai_research` asks the provider once more, for free.
- Read everything with `get_content_research_collection`; the collections of an opportunity with `list_content_research_collections`.

## 3. Brief

- Proposal: `quote_content_brief_generation` (with `sourceJobIds` and `baseVersion`), then `start_content_brief_generation` with `quoteHash` and `acceptCost: true`. Poll `get_content_brief_generation` until `proposalState` is `available`, then `apply_content_brief_generation`, or drop it with `abandon_content_brief_generation`.
- `get_content_brief` lists the open issues that stop a review. `save_content_brief` with `expectedVersion` and `evidenceFingerprint` from the same read.

## 4. Draft

- `create_content_article_from_brief` with the brief revision id. It writes no text.
- `quote_content_article_generation` with `baseRevisionId` and `expectedVersion`: the credits (40 standard, 160 deep) and a `quoteHash`.
- `start_content_article_generation` with the same selection, the `quoteHash` and an idempotency key. Poll `get_content_job`.
- On `succeeded`: read `get_content_article_proposal` (the proposal id is the job id) and apply it with `apply_content_article_proposal`. The proposal never changes the draft by itself.
- Edit text with `update_content_article`; keep a version with `save_content_article_version`. Check the draft against the brief with `get_content_brief_assessment`.

## 5. Checks

- Editorial review: `quote_content_editorial_review`, `start_content_editorial_review`, then `get_content_editorial_review`; `decide_content_editorial_suggestion` for each suggestion, with the person.
- Claims: `get_content_claim_check`, then `save_content_claim_check`. A `supported` claim needs a source.
- Optional, paid: a Google results check (`quote_content_google_results_check`, `start_content_google_results_check`) and a search demand estimate (`quote_content_search_demand_estimate`, `start_content_search_demand_estimate`).
- Free: `inspect_content_live_page` fetches the canonical URL once and reports status, canonical, indexing and robots.txt.

## 6. Approval

- `submit_content_article_for_review` with `expectedVersion`.
- `get_content_article_approval`: what still blocks approval, and `approvalUrl`.
- `request_content_approval` with `kind: "article"`. It tells the approvers and returns `approvalUrl`. Asking again for the same revision returns the pending request and tells nobody again.
- Give the person the link and stop. `get_content_approval_request` reads the state; `list_content_approval_requests` lists them.

## 7. After publication

- `get_content_publication_lifecycle`: pull request, deployment and live check, each separate. `get_content_publication_history` for the past.
- `verify_content_publication_live` checks the live page again. Free.
- Monitoring of linked prompts: `list_article_monitoring_links`, `get_article_monitoring_results` (7, 14 or 28 days), `get_article_monitoring_outcomes`, `get_article_monitoring_schedule`. `control_article_monitoring` pauses or resumes one link, or admits a rerun. A person links prompts and sets the monitoring in the app.

## Jobs and their states

`get_content_job` returns `state`:

| State               | What to do                                                                                                                                              |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `queued`, `running` | Poll again in a few seconds                                                                                                                             |
| `succeeded`         | Read the result (final)                                                                                                                                 |
| `cancelled`         | Stop (final)                                                                                                                                            |
| `waiting_budget`    | The allowance, credits or a cap paused it. Tell the person; `resume_content_job` only when there is room and the person agrees (it holds credits again) |
| `attention`         | A step failed: `retry_content_job_delivery` with the step's delivery id                                                                                 |

`list_content_jobs` lists a brand's jobs. A brand runs at most two at a time.
