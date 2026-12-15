---

type: fixed
error: false
---

{
"roles": [
{
"assignable": false,
"permissions": {
"ac": [
"create",
"read",
"update",
"delete"
],
"alert": [
"read",
"create",
"update",
"delete"
],
"api": [
"ingest_browser",
"ingest_server",
"analytics_read",
"visibility_read",
"prompts_read",
"prompts_write",
"citations_read",
"exports_read",
"webhooks_manage",
"management_write"
],
"api_key": [
"read",
"create",
"rotate",
"revoke"
],
"apiKey": [
"create",
"read",
"update",
"delete"
],
"audit_log": [
"read"
],
"billing": [
"read",
"manage"
],
"brand": [
"read",
"create",
"update",
"delete"
],
"citation": [
"read",
"diff",
"export"
],
"competitor": [
"read",
"create",
"update",
"delete"
],
"content": [
"view",
"edit",
"review",
"approve",
"publish",
"manage_destinations"
],
"custom_role": [
"manage"
],
"dashboard": [
"overview",
"human_analytics",
"crawler_analytics",
"raw_logs",
"visibility",
"prompts",
"citations",
"recommendations",
"reports",
"usage"
],
"invitation": [
"create",
"cancel"
],
"member": [
"read",
"invite",
"update_role",
"remove",
"create",
"update",
"delete"
],
"organization": [
"read",
"update",
"delete",
"transfer"
],
"plan": [
"read",
"manage"
],
"platform_admin": [
"support_read",
"impersonate",
"billing_override",
"plan_override",
"break_glass",
"content_write"
],
"prompt": [
"read",
"create",
"update",
"delete",
"run",
"pause"
],
"recommendation": [
"read",
"generate",
"mark_done"
],
"report": [
"read",
"create",
"export",
"schedule"
],
"session": [
"list",
"revoke",
"delete"
],
"sso": [
"manage"
],
"team": [
"create",
"update",
"delete"
],
"usage": [
"read"
],
"user": [
"create",
"list",
"set-role",
"ban",
"impersonate",
"impersonate-admins",
"delete",
"set-password",
"set-email",
"set-phone",
"get",
"update"
],
"website": [
"read",
"create",
"update",
"delete"
],
"workspace": [
"read",
"create",
"update",
"delete"
]
},
"role": "owner"
},
{
"assignable": true,
"permissions": {
"ac": [
"create",
"read",
"update",
"delete"
],
"alert": [
"read",
"create",
"update",
"delete"
],
"api": [
"ingest_browser",
"ingest_server",
"analytics_read",
"visibility_read",
"prompts_read",
"prompts_write",
"citations_read",
"exports_read",
"webhooks_manage",
"management_write"
],
"api_key": [
"read",
"create",
"rotate",
"revoke"
],
"apiKey": [
"create",
"read",
"update",
"delete"
],
"audit_log": [
"read"
],
"billing": [
"read",
"manage"
],
"brand": [
"read",
"create",
"update",
"delete"
],
"citation": [
"read",
"diff",
"export"
],
"competitor": [
"read",
"create",
"update",
"delete"
],
"content": [
"view",
"edit",
"review",
"approve",
"publish",
"manage_destinations"
],
"dashboard": [
"overview",
"human_analytics",
"crawler_analytics",
"raw_logs",
"visibility",
"prompts",
"citations",
"recommendations",
"reports",
"usage"
],
"invitation": [
"create",
"cancel"
],
"member": [
"read",
"invite",
"update_role",
"remove",
"create",
"update",
"delete"
],
"organization": [
"read",
"update"
],
"plan": [
"read",
"manage"
],
"prompt": [
"read",
"create",
"update",
"delete",
"run",
"pause"
],
"recommendation": [
"read",
"generate",
"mark_done"
],
"report": [
"read",
"create",
"export",
"schedule"
],
"team": [
"create",
"update",
"delete"
],
"usage": [
"read"
],
"website": [
"read",
"create",
"update",
"delete"
],
"workspace": [
"read",
"create",
"update",
"delete"
]
},
"role": "admin"
},
{
"assignable": true,
"permissions": {
"ac": [
"read"
],
"api": [
"ingest_browser",
"ingest_server",
"analytics_read",
"visibility_read",
"prompts_read",
"prompts_write",
"citations_read",
"exports_read",
"webhooks_manage",
"management_write"
],
"api_key": [
"read",
"create",
"rotate",
"revoke"
],
"apiKey": [
"create",
"read",
"update",
"delete"
],
"brand": [
"read"
],
"citation": [
"read",
"export"
],
"competitor": [
"read"
],
"dashboard": [
"overview",
"human_analytics",
"crawler_analytics",
"raw_logs",
"visibility",
"prompts",
"citations",
"recommendations",
"usage"
],
"member": [
"read"
],
"organization": [
"read"
],
"prompt": [
"read",
"create",
"update",
"run",
"pause"
],
"recommendation": [
"read",
"mark_done"
],
"report": [
"read",
"export"
],
"usage": [
"read"
],
"website": [
"read",
"create",
"update"
],
"workspace": [
"read",
"update"
]
},
"role": "developer"
},
{
"assignable": true,
"permissions": {
"ac": [
"read"
],
"api": [
"analytics_read",
"visibility_read",
"prompts_read",
"citations_read"
],
"brand": [
"read",
"create",
"update"
],
"citation": [
"read",
"diff",
"export"
],
"competitor": [
"read",
"create",
"update"
],
"dashboard": [
"overview",
"human_analytics",
"crawler_analytics",
"raw_logs",
"visibility",
"prompts",
"citations",
"recommendations",
"reports",
"usage"
],
"organization": [
"read"
],
"prompt": [
"read",
"create",
"update",
"run",
"pause"
],
"recommendation": [
"read",
"generate",
"mark_done"
],
"report": [
"read",
"create",
"export",
"schedule"
],
"usage": [
"read"
],
"website": [
"read"
],
"workspace": [
"read"
]
},
"role": "marketer"
},
{
"assignable": true,
"permissions": {
"ac": [
"read"
],
"api": [
"analytics_read",
"visibility_read",
"prompts_read",
"citations_read"
],
"brand": [
"read"
],
"citation": [
"read",
"diff",
"export"
],
"competitor": [
"read"
],
"content": [
"view"
],
"dashboard": [
"overview",
"human_analytics",
"crawler_analytics",
"raw_logs",
"visibility",
"prompts",
"citations",
"recommendations",
"reports",
"usage"
],
"organization": [
"read"
],
"prompt": [
"read"
],
"recommendation": [
"read",
"mark_done"
],
"report": [
"read",
"export"
],
"usage": [
"read"
],
"website": [
"read"
],
"workspace": [
"read"
]
},
"role": "analyst"
},
{
"assignable": true,
"permissions": {
"ac": [
"read"
],
"api": [
"analytics_read",
"visibility_read",
"prompts_read",
"citations_read"
],
"brand": [
"read"
],
"citation": [
"read"
],
"competitor": [
"read"
],
"content": [
"view"
],
"dashboard": [
"overview",
"human_analytics",
"crawler_analytics",
"visibility",
"prompts",
"citations",
"recommendations",
"reports",
"usage"
],
"organization": [
"read"
],
"prompt": [
"read"
],
"recommendation": [
"read"
],
"report": [
"read"
],
"usage": [
"read"
],
"website": [
"read"
],
"workspace": [
"read"
]
},
"role": "viewer"
},
{
"assignable": true,
"permissions": {
"ac": [
"read"
],
"billing": [
"read",
"manage"
],
"member": [
"read"
],
"organization": [
"read"
],
"plan": [
"read",
"manage"
],
"usage": [
"read"
],
"workspace": [
"read"
]
},
"role": "billing"
},
{
"assignable": true,
"permissions": {
"ac": [
"read"
],
"api": [
"analytics_read",
"visibility_read",
"prompts_read",
"citations_read"
],
"brand": [
"read"
],
"citation": [
"read",
"diff",
"export"
],
"competitor": [
"read"
],
"content": [
"view"
],
"dashboard": [
"overview",
"human_analytics",
"crawler_analytics",
"raw_logs",
"visibility",
"prompts",
"citations",
"recommendations",
"reports",
"usage"
],
"organization": [
"read"
],
"prompt": [
"read"
],
"recommendation": [
"read",
"mark_done"
],
"report": [
"read",
"export"
],
"usage": [
"read"
],
"website": [
"read"
],
"workspace": [
"read"
]
},
"role": "member"
}
]
}
