# AI crawlers

An AI crawler request is one observed HTTP request from an AI company's crawler (GPTBot, ClaudeBot, PerplexityBot and others) to the website. Notou AI records it at the website's server or edge. It is not a citation and not a human visit.

## What to read

| Question                                 | Tool                           | Notes                                                                                                                               |
| ---------------------------------------- | ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------- |
| How much do AI crawlers fetch, and who?  | `get_crawler_summary`          | Totals, providers, status codes, top pages, the newest 20 requests. Send `insights=0` to skip the slower crawled-but-not-cited part |
| More or less than before?                | `get_crawler_traffic`          | The change against the previous range of the same length                                                                            |
| Which pages, sorted?                     | `list_crawled_pages`           | Paged with `page` and `pageSize` (at most 50)                                                                                       |
| One page in detail                       | `get_crawled_page`             | Providers, purposes (`ai_training`, `ai_search`), a time series and the newest requests for one path                                |
| Which important pages are never fetched? | `get_crawl_coverage`           | Each page is `active`, `stale`, `error_blocked` or `never_seen`                                                                     |
| What stops crawlers?                     | `get_crawler_diagnostics`      | Status buckets, blocked paths, the robots.txt rules that blocked requests                                                           |
| The newest requests                      | `list_recent_crawler_requests` | The 50 newest                                                                                                                       |

## Reading the results

- **No requests at all.** Crawler capture may not be installed. Check with `notou install check` (see `notou-install-tracking`) before saying that AI crawlers ignore the site.
- **Many `4xx` or `5xx`.** Name the paths from `get_crawler_diagnostics`. A fix belongs to the person who owns the website.
- **Blocked by robots.txt.** Say which rule blocked which crawler. Do not tell the person to allow every crawler: that is their choice.
- **Crawled but not cited.** The page is reachable, but no sampled answer cites it. That is a content question for `notou-content-agent`, not a crawl problem.

## Words to use

Say "AI crawler requests", not "AI visits". Say "citations in the sampled answers", not "AI traffic". Say "AI-referred sessions" for humans who arrive from an assistant.
