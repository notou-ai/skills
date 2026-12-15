# Operations of notou-source-outreach

"core" means the tool is in the default MCP list. A toolset in backticks means `?toolsets=<name>`, or `call_operation` with the operation id.

| Operation              | MCP tool                               | CLI                       | Class         |
| ---------------------- | -------------------------------------- | ------------------------- | ------------- |
| `getSourceBreakdown`   | `get_source_breakdown` (`visibility`)  | `notou sources breakdown` | read          |
| `listSourceOutreach`   | `list_source_outreach` (core)          | `notou sources outreach`  | read          |
| `updateSourceOutreach` | `update_source_outreach` (core)        | `notou sources review`    | write: data   |
| `listSourceAssignees`  | `list_source_assignees` (`visibility`) | `notou sources assignees` | read          |
| `getSourceLinks`       | `get_source_links` (`visibility`)      | `notou sources links`     | read          |
| `refreshSources`       | `refresh_sources` (`visibility`)       | `notou sources refresh`   | write: capped |
