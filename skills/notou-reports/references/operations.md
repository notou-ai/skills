# Operations of notou-reports

"core" means the tool is in the default MCP list. A toolset in backticks means `?toolsets=<name>`, or `call_operation` with the operation id. The PDF is binary: download it with an HTTP client (see SKILL.md step 6).

| Operation           | MCP tool                          | CLI                     | Class                    |
| ------------------- | --------------------------------- | ----------------------- | ------------------------ |
| `listReports`       | `list_reports` (core)             | `notou reports list`    | read                     |
| `getReport`         | `get_report` (core)               | `notou reports get`     | read                     |
| `createReport`      | `create_report` (`reports`)       | `notou reports create`  | write: data              |
| `updateReport`      | `update_report` (`reports`)       | `notou reports update`  | write: data              |
| `shareReport`       | `share_report` (`reports`)        | `notou reports share`   | write: data              |
| `revokeReportShare` | `revoke_report_share` (`reports`) | `notou reports unshare` | write: data, destructive |
| `deleteReport`      | `delete_report` (`reports`)       | `notou reports delete`  | write: data, destructive |
| `downloadReportPdf` | none                              | `notou reports pdf`     | read                     |
