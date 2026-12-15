# Operations of notou-install-tracking

"core" means the tool is in the default MCP list. A toolset in backticks means `?toolsets=<name>`, or `call_operation` with the operation id. The SDK calls the ingest operations (`ingestBrowserEvents`, `ingestCrawlerRequest`) from the website. The agent never calls them.

| Operation                         | MCP tool                                    | CLI                              | Class                       |
| --------------------------------- | ------------------------------------------- | -------------------------------- | --------------------------- |
| `getOnboardingInstallationStatus` | `get_onboarding_installation_status` (core) | `notou onboarding installation`  | read                        |
| `setUpWorkspace`                  | `set_up_workspace` (`brands`)               | `notou workspaces setup`         | write: data                 |
| `getBrandSettings`                | `get_brand_settings` (`brands`)             | `notou brand settings get`       | read                        |
| `listBrandIngestKeys`             | `list_brand_ingest_keys` (`brands`)         | `notou brand ingest keys list`   | read                        |
| `rotateBrandIngestKey`            | none                                        | `notou brand ingest keys rotate` | write: account, destructive |
| `getAnalyticsOverview`            | `get_analytics_overview` (`analytics`)      | `notou analytics overview`       | read                        |
| `ingestBrowserEvents`             | none                                        | none                             | write: data                 |
| `ingestCrawlerRequest`            | none                                        | none                             | write: data                 |
