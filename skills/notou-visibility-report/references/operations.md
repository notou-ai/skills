# Operations of notou-visibility-report

Every operation is a read and costs nothing. "core" means the tool is in the default MCP list; a toolset in backticks means `?toolsets=<name>` or `call_operation`. The hand-written core tools `get_visibility`, `get_competitors` and `get_sources` give compact versions of the overview, the competitors and the sources.

| Operation                        | MCP tool                                            | CLI                                | Class |
| -------------------------------- | --------------------------------------------------- | ---------------------------------- | ----- |
| `getVisibilityOverview`          | `get_visibility_overview` (core)                    | `notou visibility overview`        | read  |
| `getVisibilityShareOfVoice`      | `get_visibility_share_of_voice` (core)              | `notou visibility share-of-voice`  | read  |
| `getPromptEngineGrid`            | `get_prompt_engine_grid` (core)                     | `notou visibility grid`            | read  |
| `listVisibilityBrandRanking`     | `list_visibility_brand_ranking` (`visibility`)      | `notou visibility brand-ranking`   | read  |
| `listVisibilityCitedDomains`     | `list_visibility_cited_domains` (`visibility`)      | `notou visibility cited-domains`   | read  |
| `getVisibilityScorecard`         | `get_visibility_scorecard` (`visibility`)           | `notou visibility scorecard`       | read  |
| `getVisibilitySummary`           | `get_visibility_summary` (`visibility`)             | `notou visibility summary`         | read  |
| `getVisibilitySegments`          | `get_visibility_segments` (`visibility`)            | `notou visibility segments`        | read  |
| `getVisibilityCitationLedger`    | `get_visibility_citation_ledger` (`visibility`)     | `notou visibility citation-ledger` | read  |
| `getVisibilityGoogleSerpSummary` | `get_visibility_google_serp_summary` (`visibility`) | `notou visibility google-serp`     | read  |
| `listCompetitors`                | `list_competitors` (core)                           | `notou competitors list`           | read  |
| `getCompetitorDetail`            | `get_competitor_detail` (`visibility`)              | `notou competitors detail`         | read  |
| `getCompetitorNames`             | `get_competitor_names` (`visibility`)               | `notou competitors names`          | read  |
| `getSourceBreakdown`             | `get_source_breakdown` (`visibility`)               | `notou sources breakdown`          | read  |
| `getCitedPages`                  | `get_cited_pages` (core)                            | `notou analytics cited-pages`      | read  |
| `listPromptDiffs`                | `list_prompt_diffs` (`visibility`)                  | `notou prompt diffs list`          | read  |
| `listVisibilityRuns`             | `list_visibility_runs` (`visibility`)               | `notou visibility runs list`       | read  |
| `getVisibilityRun`               | `get_visibility_run` (`visibility`)                 | `notou visibility runs get`        | read  |
| `getMarketSnapshot`              | `get_market_snapshot` (core)                        | `notou market snapshot get`        | read  |
