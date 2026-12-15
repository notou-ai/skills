# Operations of notou-content-agent

"core" means the tool is in the default MCP list; a toolset in backticks means `?toolsets=<name>` or `call_operation`.

## Contents

- Opportunities and research
- Brief and draft
- Jobs
- Checks
- Approval and publication
- Monitoring
- Destinations and allowance
- Person only

## Opportunities and research

| Operation                         | MCP tool                                         | CLI                                          | Class          |
| --------------------------------- | ------------------------------------------------ | -------------------------------------------- | -------------- |
| `listContentOpportunities`        | `list_content_opportunities` (core)              | `notou content opportunities list`           | read           |
| `getContentOpportunity`           | `get_content_opportunity` (core)                 | `notou content opportunities get`            | read           |
| `refreshContentOpportunities`     | `refresh_content_opportunities` (`content`)      | `notou content opportunities refresh`        | write: data    |
| `reviewContentOpportunity`        | `review_content_opportunity` (`content`)         | `notou content opportunities review`         | write: data    |
| `listContentOpportunityMatches`   | `list_content_opportunity_matches` (`content`)   | `notou content opportunities list-matches`   | read           |
| `listContentOpportunityTemplates` | `list_content_opportunity_templates` (`content`) | `notou content opportunities list-templates` | read           |
| `createContentResearchCollection` | `create_content_research_collection` (`content`) | `notou content research create`              | write: data    |
| `listContentResearchCollections`  | `list_content_research_collections` (core)       | `notou content research list`                | read           |
| `getContentResearchCollection`    | `get_content_research_collection` (core)         | `notou content research get`                 | read           |
| `quoteContentResearchSearch`      | `quote_content_research_search` (`content`)      | `notou content research quote-search`        | write: data    |
| `startContentResearchSearch`      | `start_content_research_search` (`content`)      | `notou content research start-search`        | write: credits |
| `quoteContentAiResearch`          | `quote_content_ai_research` (`content`)          | `notou content research quote-ai`            | write: data    |
| `startContentAiResearch`          | `start_content_ai_research` (`content`)          | `notou content research start-ai`            | write: credits |
| `getContentAiResearch`            | `get_content_ai_research` (`content`)            | `notou content research get-ai`              | read           |
| `collectContentAiResearch`        | `collect_content_ai_research` (`content`)        | `notou content research collect-ai`          | write: data    |

## Brief and draft

| Operation                       | MCP tool                                       | CLI                                       | Class          |
| ------------------------------- | ---------------------------------------------- | ----------------------------------------- | -------------- |
| `getContentBrief`               | `get_content_brief` (core)                     | `notou content briefs get`                | read           |
| `quoteContentBriefGeneration`   | `quote_content_brief_generation` (`content`)   | `notou content briefs quote`              | write: data    |
| `startContentBriefGeneration`   | `start_content_brief_generation` (`content`)   | `notou content briefs start`              | write: credits |
| `getContentBriefGeneration`     | `get_content_brief_generation` (`content`)     | `notou content briefs get-proposal`       | read           |
| `listContentBriefGenerations`   | `list_content_brief_generations` (`content`)   | `notou content briefs list-proposals`     | read           |
| `applyContentBriefGeneration`   | `apply_content_brief_generation` (`content`)   | `notou content briefs apply-proposal`     | write: data    |
| `abandonContentBriefGeneration` | `abandon_content_brief_generation` (`content`) | `notou content briefs abandon`            | write: data    |
| `saveContentBrief`              | `save_content_brief` (`content`)               | `notou content briefs save`               | write: data    |
| `createContentArticleFromBrief` | `create_content_article_from_brief` (core)     | `notou content briefs create-article`     | write: data    |
| `listContentArticles`           | `list_content_articles` (`content`)            | `notou content articles list`             | read           |
| `createContentArticle`          | `create_content_article` (`content`)           | `notou content articles create`           | write: data    |
| `getContentArticle`             | `get_content_article` (core)                   | `notou content articles get`              | read           |
| `getContentArticleBrief`        | `get_content_article_brief` (`content`)        | `notou content briefs get-for-article`    | read           |
| `getContentBriefArticle`        | `get_content_brief_article` (`content`)        | `notou content briefs get-article`        | read           |
| `quoteContentArticleGeneration` | `quote_content_article_generation` (`content`) | `notou content articles quote-generation` | write: data    |
| `startContentArticleGeneration` | `start_content_article_generation` (`content`) | `notou content articles generate`         | write: credits |
| `listContentArticleProposals`   | `list_content_article_proposals` (`content`)   | `notou content proposals list`            | read           |
| `getContentArticleProposal`     | `get_content_article_proposal` (`content`)     | `notou content proposals get`             | read           |
| `applyContentArticleProposal`   | `apply_content_article_proposal` (`content`)   | `notou content proposals apply`           | write: data    |
| `updateContentArticle`          | `update_content_article` (`content`)           | `notou content articles update`           | write: data    |
| `saveContentArticleVersion`     | `save_content_article_version` (`content`)     | `notou content articles save-version`     | write: data    |
| `getContentBriefAssessment`     | `get_content_brief_assessment` (`content`)     | `notou content briefs assess-coverage`    | read           |
| `importContentPage`             | `import_content_page` (`content`)              | `notou content pages import`              | write: data    |
| `exportContentArticle`          | `export_content_article` (`content`)           | `notou content articles export`           | read           |

## Jobs

| Operation                 | MCP tool                                 | CLI                                 | Class                    |
| ------------------------- | ---------------------------------------- | ----------------------------------- | ------------------------ |
| `listContentJobs`         | `list_content_jobs` (`content`)          | `notou content jobs list`           | read                     |
| `getContentJob`           | `get_content_job` (`content`)            | `notou content jobs get`            | read                     |
| `resumeContentJob`        | `resume_content_job` (`content`)         | `notou content jobs resume`         | write: credits           |
| `retryContentJobDelivery` | `retry_content_job_delivery` (`content`) | `notou content jobs retry-delivery` | write: data              |
| `cancelContentJob`        | `cancel_content_job` (`content`)         | `notou content jobs cancel`         | write: data, destructive |

## Checks

| Operation                          | MCP tool                                           | CLI                                      | Class          |
| ---------------------------------- | -------------------------------------------------- | ---------------------------------------- | -------------- |
| `quoteContentEditorialReview`      | `quote_content_editorial_review` (`content`)       | `notou content editorial reviews quote`  | read           |
| `startContentEditorialReview`      | `start_content_editorial_review` (`content`)       | `notou content editorial reviews start`  | write: credits |
| `getContentEditorialReview`        | `get_content_editorial_review` (core)              | `notou content editorial reviews get`    | read           |
| `listContentEditorialReviews`      | `list_content_editorial_reviews` (`content`)       | `notou content editorial reviews list`   | read           |
| `decideContentEditorialSuggestion` | `decide_content_editorial_suggestion` (`content`)  | `notou content editorial reviews decide` | write: data    |
| `getContentClaimCheck`             | `get_content_claim_check` (core)                   | `notou content claims get`               | read           |
| `saveContentClaimCheck`            | `save_content_claim_check` (`content`)             | `notou content claims save`              | write: data    |
| `listContentComments`              | `list_content_comments` (`content`)                | `notou content comments list`            | read           |
| `createContentComment`             | `create_content_comment` (`content`)               | `notou content comments create`          | write: data    |
| `getContentAssessment`             | `get_content_assessment` (core)                    | `notou content assessments get`          | read           |
| `quoteContentGoogleResultsCheck`   | `quote_content_google_results_check` (`content`)   | `notou content google results quote`     | write: data    |
| `startContentGoogleResultsCheck`   | `start_content_google_results_check` (`content`)   | `notou content google results start`     | write: credits |
| `listContentGoogleResultsChecks`   | `list_content_google_results_checks` (`content`)   | `notou content google results list`      | read           |
| `quoteContentSearchDemandEstimate` | `quote_content_search_demand_estimate` (`content`) | `notou content search demand quote`      | write: data    |
| `startContentSearchDemandEstimate` | `start_content_search_demand_estimate` (`content`) | `notou content search demand start`      | write: credits |
| `listContentSearchDemandEstimates` | `list_content_search_demand_estimates` (`content`) | `notou content search demand list`       | read           |
| `inspectContentLivePage`           | `inspect_content_live_page` (core)                 | `notou content assessments inspect`      | write: data    |

## Approval and publication

| Operation                             | MCP tool                                              | CLI                                     | Class       |
| ------------------------------------- | ----------------------------------------------------- | --------------------------------------- | ----------- |
| `submitContentArticleForReview`       | `submit_content_article_for_review` (core)            | `notou content articles submit`         | write: data |
| `getContentArticleApproval`           | `get_content_article_approval` (`content`)            | `notou content articles approval`       | read        |
| `requestContentApproval`              | `request_content_approval` (core)                     | `notou content approvals request`       | write: data |
| `getContentApprovalRequest`           | `get_content_approval_request` (`content`)            | `notou content approvals get`           | read        |
| `listContentApprovalRequests`         | `list_content_approval_requests` (`content`)          | `notou content approvals list`          | read        |
| `getContentPublicationLifecycle`      | `get_content_publication_lifecycle` (core)            | `notou content publications lifecycle`  | read        |
| `getContentPublicationHistory`        | `get_content_publication_history` (`content`)         | `notou content publications history`    | read        |
| `getContentPublicationSendCapability` | `get_content_publication_send_capability` (`content`) | `notou content publications capability` | read        |
| `getContentPublicationPreview`        | `get_content_publication_preview` (`content`)         | `notou content publications preview`    | read        |
| `getContentPublicationArticleExport`  | `get_content_publication_article_export` (`content`)  | `notou content publications export`     | read        |
| `verifyContentPublicationLive`        | `verify_content_publication_live` (`content`)         | `notou content publications verify`     | write: data |

## Monitoring

| Operation                           | MCP tool                                           | CLI                                      | Class       |
| ----------------------------------- | -------------------------------------------------- | ---------------------------------------- | ----------- |
| `listArticleMonitoringLinks`        | `list_article_monitoring_links` (core)             | `notou content monitoring list`          | read        |
| `getArticleMonitoringResults`       | `get_article_monitoring_results` (core)            | `notou content monitoring results`       | read        |
| `getArticleMonitoringOutcomes`      | `get_article_monitoring_outcomes` (`content`)      | `notou content monitoring outcomes`      | read        |
| `getArticleMonitoringSchedule`      | `get_article_monitoring_schedule` (`content`)      | `notou content monitoring schedule`      | read        |
| `getArticleMonitoringSetup`         | `get_article_monitoring_setup` (`content`)         | `notou content monitoring setup`         | read        |
| `getArticleMonitoringConfiguration` | `get_article_monitoring_configuration` (`content`) | `notou content monitoring configuration` | read        |
| `controlArticleMonitoring`          | `control_article_monitoring` (`content`)           | `notou content monitoring control`       | write: data |

## Destinations and allowance

| Operation                      | MCP tool                                      | CLI                                  | Class |
| ------------------------------ | --------------------------------------------- | ------------------------------------ | ----- |
| `getContentAllowance`          | `get_content_allowance` (`billing`)           | `notou content allowance get`        | read  |
| `listContentDestinations`      | `list_content_destinations` (core)            | `notou content destinations list`    | read  |
| `getContentDestination`        | `get_content_destination` (`content`)         | `notou content destinations get`     | read  |
| `getContentDestinationCatalog` | `get_content_destination_catalog` (`content`) | `notou content destinations catalog` | read  |
| `getContentGitHubConnection`   | `get_content_git_hub_connection` (`content`)  | `notou content github connection`    | read  |

## Person only

These operations exist so that a person can do them in the app. A key or a token always gets `human_approval_required` or `human_confirmation_required` with a link. Never call them; give the person the link.

| Operation                             | MCP tool           | CLI                                         | Class       |
| ------------------------------------- | ------------------ | ------------------------------------------- | ----------- |
| `approveContentArticle`               | none (person only) | `notou content articles approve`            | person only |
| `approveContentPublication`           | none (person only) | `notou content publications approve`        | person only |
| `sendContentPublication`              | none (person only) | `notou content publications send`           | person only |
| `cancelContentPublicationSend`        | none (person only) | `notou content publications cancel-send`    | person only |
| `revertContentPublication`            | none (person only) | `notou content publications revert`         | person only |
| `previewContentPublicationRevert`     | none (person only) | `notou content publications preview-revert` | person only |
| `approveContentPublicationRevert`     | none (person only) | `notou content publications approve-revert` | person only |
| `checkContentPublicationRevert`       | none (person only) | `notou content publications check-revert`   | person only |
| `createContentPublicationPreview`     | none (person only) | `notou content publications create-preview` | person only |
| `revokeContentPublicationApproval`    | none (person only) | `notou content publications revoke`         | person only |
| `recoverContentPublicationStagedPull` | none (person only) | `notou content publications recover`        | person only |
| `linkArticleMonitoringPrompt`         | none (person only) | `notou content monitoring link`             | person only |
| `configureArticleMonitoring`          | none (person only) | `notou content monitoring configure`        | person only |
| `connectContentGitHub`                | none (person only) | `notou content github connect`              | person only |
| `authorizeContentGitHub`              | none (person only) | `notou content github authorize`            | person only |
| `chooseContentGitHubRepository`       | none (person only) | `notou content github choose-repository`    | person only |
| `checkContentGitHubAccess`            | none (person only) | `notou content github check-access`         | person only |
| `cancelContentGitHubAuthorization`    | none (person only) | `notou content github cancel-authorization` | person only |
| `changeContentDestination`            | none (person only) | `notou content destinations change`         | person only |
