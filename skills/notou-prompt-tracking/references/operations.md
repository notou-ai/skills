# Operations of notou-prompt-tracking

"core" means the tool is in the default MCP list; a toolset in backticks means `?toolsets=<name>` or `call_operation`. The hand-written core tool `list_prompts` lists the tracked prompts.

| Operation                   | MCP tool                                   | CLI                              | Class                    |
| --------------------------- | ------------------------------------------ | -------------------------------- | ------------------------ |
| `listPrompts`               | `list_prompts` (core)                      | `notou prompts list`             | read                     |
| `getPrompt`                 | `get_prompt` (`visibility`)                | `notou prompts get`              | read                     |
| `getPromptsSummary`         | `get_prompts_summary` (`visibility`)       | `notou prompts summary`          | read                     |
| `createPrompt`              | `create_prompt` (core)                     | `notou prompts create`           | write: data              |
| `createPromptsInBulk`       | `create_prompts_in_bulk` (`visibility`)    | `notou prompts bulk-create`      | write: data              |
| `updatePrompt`              | `update_prompt` (`visibility`)             | `notou prompts update`           | write: data              |
| `deletePrompt`              | `delete_prompt` (`visibility`)             | `notou prompts delete`           | write: data, destructive |
| `getPromptMonitoring`       | `get_prompt_monitoring` (`visibility`)     | `notou prompts get-monitoring`   | read                     |
| `updatePromptMonitoring`    | `update_prompt_monitoring` (`visibility`)  | `notou prompts set-monitoring`   | write: data              |
| `listVisibilityTopics`      | `list_visibility_topics` (`visibility`)    | `notou visibility topics list`   | read                     |
| `createVisibilityTopic`     | `create_visibility_topic` (`visibility`)   | `notou visibility topics create` | write: data              |
| `updateVisibilityTopic`     | `update_visibility_topic` (`visibility`)   | `notou visibility topics update` | write: data              |
| `deleteVisibilityTopic`     | `delete_visibility_topic` (`visibility`)   | `notou visibility topics delete` | write: data, destructive |
| `listCompetitors`           | `list_competitors` (core)                  | `notou competitors list`         | read                     |
| `createCompetitor`          | `create_competitor` (core)                 | `notou competitors create`       | write: data              |
| `updateCompetitor`          | `update_competitor` (`visibility`)         | `notou competitors update`       | write: data              |
| `deleteCompetitor`          | `delete_competitor` (`visibility`)         | `notou competitors delete`       | write: data, destructive |
| `getBrandMarkets`           | `get_brand_markets` (core)                 | `notou brand markets get`        | read                     |
| `updateBrandMarkets`        | `update_brand_markets` (`brands`)          | `notou brand markets update`     | write: data              |
| `getBrandEngines`           | `get_brand_engines` (core)                 | `notou brand engines get`        | read                     |
| `updateBrandEngines`        | `update_brand_engines` (`brands`)          | `notou brand engines update`     | write: data              |
| `startDiscoverySuggestions` | `start_discovery_suggestions` (core)       | `notou suggestions start`        | write: capped            |
| `getDiscoverySuggestions`   | `get_discovery_suggestions` (`visibility`) | `notou suggestions get`          | read                     |
| `getPromptDemand`           | `get_prompt_demand` (`visibility`)         | `notou prompt demand get`        | read                     |
| `refreshPromptDemand`       | `refresh_prompt_demand` (`visibility`)     | `notou prompt demand refresh`    | write: capped            |
| `runPrompt`                 | `run_prompt` (core)                        | `notou prompts run`              | write: credits           |
| `listPromptRuns`            | `list_prompt_runs` (`visibility`)          | `notou prompt runs list`         | read                     |
| `getPromptRun`              | `get_prompt_run` (`visibility`)            | `notou prompt runs get`          | read                     |
| `listPromptCitations`       | `list_prompt_citations` (`visibility`)     | `notou prompt citations list`    | read                     |
| `listPromptDiffs`           | `list_prompt_diffs` (`visibility`)         | `notou prompt diffs list`        | read                     |
| `getPromptVisibility`       | `get_prompt_visibility` (`visibility`)     | `notou prompts get-visibility`   | read                     |
