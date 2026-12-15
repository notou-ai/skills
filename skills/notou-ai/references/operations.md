# Operations of notou-ai

The workspace-level operations. Every other skill has its own table. "core" means the tool is in the default MCP list; a toolset in backticks means `?toolsets=<name>` or `call_operation`.

| Operation           | MCP tool                            | CLI                      | Class |
| ------------------- | ----------------------------------- | ------------------------ | ----- |
| `listWorkspaces`    | `list_workspaces` (core)            | `notou workspaces list`  | read  |
| `getWorkspace`      | `get_workspace` (`workspace`)       | `notou workspaces get`   | read  |
| `searchWorkspace`   | `search_workspace` (core)           | `notou workspace search` | read  |
| `getFeed`           | `get_feed` (core)                   | `notou feed get`         | read  |
| `getAgentsOverview` | `get_agents_overview` (`workspace`) | `notou agents overview`  | read  |
