# Operations of notou-research

"core" means the tool is in the default MCP list. A toolset in backticks means `?toolsets=<name>`, or `call_operation` with the operation id. An agent without a write scope can ask a person to add a Google search with the hand-written `propose_google_search`.

## Contents

- AI prompts
- Google searches research
- Trends
- Tracked Google searches
- Search Console and GA4

## AI prompts

| Operation            | MCP tool                      | CLI                          | Class         |
| -------------------- | ----------------------------- | ---------------------------- | ------------- |
| `getResearchPrompts` | `get_research_prompts` (core) | `notou research prompts get` | read          |
| `runResearchPrompt`  | `run_research_prompt` (core)  | `notou research prompts run` | write: capped |

## Google searches research

| Operation              | MCP tool                              | CLI                            | Class         |
| ---------------------- | ------------------------------------- | ------------------------------ | ------------- |
| `getResearchSearches`  | `get_research_searches` (`research`)  | `notou research searches get`  | read          |
| `runResearchSearches`  | `run_research_searches` (`research`)  | `notou research searches run`  | write: capped |
| `saveResearchSearches` | `save_research_searches` (`research`) | `notou research searches save` | write: data   |

## Trends

| Operation                  | MCP tool                                   | CLI                                 | Class                    |
| -------------------------- | ------------------------------------------ | ----------------------------------- | ------------------------ |
| `getResearchTrends`        | `get_research_trends` (`research`)         | `notou research trends get`         | read                     |
| `runResearchTrends`        | `run_research_trends` (`research`)         | `notou research trends run`         | write: capped            |
| `saveResearchTrendsTerm`   | `save_research_trends_term` (`research`)   | `notou research trends save-term`   | write: data              |
| `deleteResearchTrendsTerm` | `delete_research_trends_term` (`research`) | `notou research trends delete-term` | write: data, destructive |

## Tracked Google searches

| Operation                  | MCP tool                                   | CLI                            | Class                    |
| -------------------------- | ------------------------------------------ | ------------------------------ | ------------------------ |
| `listGoogleSearches`       | `list_google_searches` (core)              | `notou google searches list`   | read                     |
| `addGoogleSearches`        | `add_google_searches` (core)               | `notou google searches add`    | write: capped            |
| `getGoogleSearch`          | `get_google_search` (`research`)           | `notou google searches get`    | read                     |
| `updateGoogleSearch`       | `update_google_search` (`research`)        | `notou google searches update` | write: data              |
| `deleteGoogleSearch`       | `delete_google_search` (`research`)        | `notou google searches delete` | write: data, destructive |
| `listGoogleCompetitorGaps` | `list_google_competitor_gaps` (`research`) | `notou google searches gaps`   | read                     |
| `searchGooglePlaces`       | `search_google_places` (`research`)        | `notou google places search`   | read                     |
| `deleteGooglePlace`        | `delete_google_place` (`research`)         | `notou google places delete`   | write: data, destructive |

## Search Console and GA4

| Operation                       | MCP tool                                         | CLI                                  | Class |
| ------------------------------- | ------------------------------------------------ | ------------------------------------ | ----- |
| `getGoogleConnection`           | `get_google_connection` (`workspace`)            | `notou google connection get`        | read  |
| `getGoogleConnectLink`          | `get_google_connect_link` (`workspace`)          | `notou google connection connect`    | read  |
| `getSearchConsoleSummary`       | `get_search_console_summary` (`research`)        | `notou search console summary`       | read  |
| `listSearchConsoleQueries`      | `list_search_console_queries` (`research`)       | `notou search console queries`       | read  |
| `listSearchConsoleSearchClicks` | `list_search_console_search_clicks` (`research`) | `notou search console search-clicks` | read  |
| `getGoogleAnalyticsTraffic`     | `get_google_analytics_traffic` (`research`)      | `notou google analytics traffic`     | read  |
| `getGoogleAnalyticsPage`        | `get_google_analytics_page` (`research`)         | `notou google analytics page`        | read  |
