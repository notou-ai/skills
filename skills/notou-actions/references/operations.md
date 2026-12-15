# Operations of notou-actions

"core" means the tool is in the default MCP list. A toolset in backticks means `?toolsets=<name>`, or `call_operation` with the operation id. `listActions` is also the hand-written `list_actions`.

| Operation             | MCP tool                            | CLI                           | Class       |
| --------------------- | ----------------------------------- | ----------------------------- | ----------- |
| `listActions`         | `list_actions` (core)               | `notou actions list`          | read        |
| `getAction`           | `get_action` (core)                 | `notou actions get`           | read        |
| `getActionSummary`    | `get_action_summary` (`actions`)    | `notou actions summary`       | read        |
| `updateAction`        | `update_action` (core)              | `notou actions update`        | write: data |
| `undoActionDismiss`   | `undo_action_dismiss` (`actions`)   | `notou actions undo-dismiss`  | write: data |
| `listActionAssignees` | `list_action_assignees` (`actions`) | `notou actions assignees`     | read        |
| `refreshActions`      | `refresh_actions` (`actions`)       | `notou actions refresh`       | write: data |
| `createAction`        | `create_action` (`actions`)         | `notou actions create`        | write: data |
| `startActionContent`  | `start_action_content` (`content`)  | `notou actions start-content` | write: data |
