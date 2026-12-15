# Operations of notou-api-client

The client has a method for every public operation; this table lists only the ones the skill uses as examples. The method is `notou.<resource>.<action>`, the same words as the CLI command.

| Operation                    | MCP tool                                       | CLI                              | Class       |
| ---------------------------- | ---------------------------------------------- | -------------------------------- | ----------- |
| `listPrompts`                | `list_prompts` (core)                          | `notou prompts list`             | read        |
| `createPrompt`               | `create_prompt` (core)                         | `notou prompts create`           | write: data |
| `getAnalyticsPages`          | `get_analytics_pages` (`analytics`)            | `notou analytics pages`          | read        |
| `listVisibilityCitedDomains` | `list_visibility_cited_domains` (`visibility`) | `notou visibility cited-domains` | read        |
