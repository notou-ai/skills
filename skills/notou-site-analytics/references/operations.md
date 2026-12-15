# Operations of notou-site-analytics

"core" means the tool is in the default MCP list. A toolset in backticks means `?toolsets=<name>`, or `call_operation` with the operation id.

## Contents

- Traffic
- Goals and funnels
- AI crawlers
- Crawled and cited
- Site audit and Site SEO

## Traffic

| Operation                | MCP tool                                 | CLI                          | Class |
| ------------------------ | ---------------------------------------- | ---------------------------- | ----- |
| `getAnalyticsTraffic`    | `get_analytics_traffic` (core)           | `notou analytics traffic`    | read  |
| `getAnalyticsOverview`   | `get_analytics_overview` (`analytics`)   | `notou analytics overview`   | read  |
| `getAnalyticsTimeseries` | `get_analytics_timeseries` (`analytics`) | `notou analytics timeseries` | read  |
| `getAnalyticsPages`      | `get_analytics_pages` (`analytics`)      | `notou analytics pages`      | read  |
| `getAnalyticsReferrers`  | `get_analytics_referrers` (`analytics`)  | `notou analytics referrers`  | read  |
| `getAnalyticsVisitors`   | `get_analytics_visitors` (`analytics`)   | `notou analytics visitors`   | read  |
| `getAnalyticsPageDays`   | `get_analytics_page_days` (`analytics`)  | `notou analytics page-days`  | read  |

## Goals and funnels

| Operation              | MCP tool                        | CLI                         | Class       |
| ---------------------- | ------------------------------- | --------------------------- | ----------- |
| `listGoals`            | `list_goals` (`analytics`)      | `notou goals list`          | read        |
| `createGoal`           | `create_goal` (`analytics`)     | `notou goals create`        | write: data |
| `getGoalConversions`   | `get_goal_conversions` (core)   | `notou goals conversions`   | read        |
| `listFunnels`          | `list_funnels` (`analytics`)    | `notou funnels list`        | read        |
| `createFunnel`         | `create_funnel` (`analytics`)   | `notou funnels create`      | write: data |
| `getFunnelConversions` | `get_funnel_conversions` (core) | `notou funnels conversions` | read        |

## AI crawlers

| Operation                   | MCP tool                                     | CLI                          | Class |
| --------------------------- | -------------------------------------------- | ---------------------------- | ----- |
| `getCrawlerSummary`         | `get_crawler_summary` (`analytics`)          | `notou crawlers summary`     | read  |
| `getCrawlerTraffic`         | `get_crawler_traffic` (`analytics`)          | `notou crawlers traffic`     | read  |
| `listCrawledPages`          | `list_crawled_pages` (`analytics`)           | `notou crawlers pages`       | read  |
| `getCrawledPage`            | `get_crawled_page` (core)                    | `notou crawlers page`        | read  |
| `getCrawlCoverage`          | `get_crawl_coverage` (`analytics`)           | `notou crawlers coverage`    | read  |
| `getCrawlerDiagnostics`     | `get_crawler_diagnostics` (core)             | `notou crawlers diagnostics` | read  |
| `listRecentCrawlerRequests` | `list_recent_crawler_requests` (`analytics`) | `notou crawlers activity`    | read  |

## Crawled and cited

| Operation                     | MCP tool                                       | CLI                                         | Class |
| ----------------------------- | ---------------------------------------------- | ------------------------------------------- | ----- |
| `getPagesCrawledNotCited`     | `get_pages_crawled_not_cited` (`analytics`)    | `notou visibility pages-crawled-not-cited`  | read  |
| `getCrawlToCitationFunnel`    | `get_crawl_to_citation_funnel` (`analytics`)   | `notou visibility crawl-to-citation-funnel` | read  |
| `getBotVsHumanComparison`     | `get_bot_vs_human_comparison` (`analytics`)    | `notou visibility bot-vs-human`             | read  |
| `getAnalyticsAnswerCitations` | `get_analytics_answer_citations` (`analytics`) | `notou analytics answer-citations`          | read  |
| `getAnalyticsPageEvidence`    | `get_analytics_page_evidence` (`analytics`)    | `notou analytics page-evidence`             | read  |

## Site audit and Site SEO

| Operation                   | MCP tool                                      | CLI                           | Class         |
| --------------------------- | --------------------------------------------- | ----------------------------- | ------------- |
| `getSiteAudit`              | `get_site_audit` (core)                       | `notou site-audit get`        | read          |
| `startSiteAuditRun`         | `start_site_audit_run` (`analytics`)          | `notou site-audit-runs start` | write: capped |
| `getSiteAuditRun`           | `get_site_audit_run` (`analytics`)            | `notou site-audit-runs get`   | read          |
| `listSiteAuditPageFindings` | `list_site_audit_page_findings` (`analytics`) | `notou site-audit pages`      | read          |
| `exportSiteAuditIssues`     | none                                          | `notou site-audit export`     | read          |
| `getSiteSeo`                | `get_site_seo` (core)                         | `notou site-seo get`          | read          |
| `analyzeSiteSeoDomain`      | `analyze_site_seo_domain` (`analytics`)       | `notou site-seo analyze`      | write: capped |
