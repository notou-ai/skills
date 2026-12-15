# Operations of notou-workspace-admin

"core" means the tool is in the default MCP list. A toolset in backticks means `?toolsets=<name>`, or `call_operation` with the operation id. Some commands in the CLI column wait for the next CLI release; until then use the MCP tool or the API.

## Contents

- API keys
- Agent activity and proposals
- Members and invitations
- Workspace, apps and Google
- Agency
- Billing
- Person only

## API keys

| Operation      | MCP tool                      | CLI                     | Class                       |
| -------------- | ----------------------------- | ----------------------- | --------------------------- |
| `listApiKeys`  | `list_api_keys` (`api_keys`)  | `notou keys list`       | read                        |
| `createApiKey` | none                          | `notou keys create`     | write: account              |
| `renameApiKey` | `rename_api_key` (`api_keys`) | `notou keys rename`     | write: account              |
| `revokeApiKey` | `revoke_api_key` (`api_keys`) | `notou keys revoke`     | write: account, destructive |

## Agent activity and proposals

| Operation             | MCP tool                              | CLI                         | Class       |
| --------------------- | ------------------------------------- | --------------------------- | ----------- |
| `getAgentsOverview`   | `get_agents_overview` (`workspace`)   | `notou agents overview`     | read        |
| `getAgentActivity`    | `get_agent_activity` (`workspace`)    | `notou agent activity get`  | read        |
| `listAgentRequests`   | `list_agent_requests` (`workspace`)   | `notou agent activity list` | read        |
| `decideAgentProposal` | `decide_agent_proposal` (`workspace`) | `notou agents decide`       | write: data |

## Members and invitations

| Operation                   | MCP tool                                     | CLI                            | Class                       |
| --------------------------- | -------------------------------------------- | ------------------------------ | --------------------------- |
| `listWorkspaceMembers`      | `list_workspace_members` (core)              | `notou members list`           | read                        |
| `listWorkspaceRoles`        | `list_workspace_roles` (`workspace`)         | `notou roles list`             | read                        |
| `listWorkspaceInvitations`  | `list_workspace_invitations` (`workspace`)   | `notou invitations list`       | read                        |
| `createWorkspaceInvitation` | `create_workspace_invitation` (core)         | `notou invitations create`     | write: account              |
| `resendWorkspaceInvitation` | `resend_workspace_invitation` (`workspace`)  | `notou invitations resend`     | write: account              |
| `cancelWorkspaceInvitation` | `cancel_workspace_invitation` (`workspace`)  | `notou invitations cancel`     | write: account, destructive |
| `updateWorkspaceMemberRole` | `update_workspace_member_role` (`workspace`) | `notou members update-role`    | write: account              |
| `createMemberRequest`       | `create_member_request` (`workspace`)        | `notou member-requests create` | write: data                 |

## Workspace, apps and Google

| Operation              | MCP tool                               | CLI                                    | Class          |
| ---------------------- | -------------------------------------- | -------------------------------------- | -------------- |
| `updateWorkspace`      | `update_workspace` (`workspace`)       | `notou workspaces update`              | write: account |
| `listConnectedApps`    | `list_connected_apps` (`workspace`)    | `notou connected apps list`            | read           |
| `listGoogleProperties` | `list_google_properties` (`workspace`) | `notou google connection properties`   | read           |
| `setGoogleProperty`    | `set_google_property` (`workspace`)    | `notou google connection set-property` | write: account |

## Agency

| Operation            | MCP tool                             | CLI                           | Class          |
| -------------------- | ------------------------------------ | ----------------------------- | -------------- |
| `listAgencyClients`  | `list_agency_clients` (`workspace`)  | `notou agency clients list`   | read           |
| `createAgencyClient` | `create_agency_client` (`workspace`) | `notou agency clients create` | write: account |

## Billing

| Operation                  | MCP tool                                  | CLI                              | Class          |
| -------------------------- | ----------------------------------------- | -------------------------------- | -------------- |
| `getBillingPlan`           | `get_billing_plan` (core)                 | `notou billing plan`             | read           |
| `getCurrentUsage`          | `get_current_usage` (`billing`)           | `notou usage current`            | read           |
| `getAllowances`            | `get_allowances` (`billing`)              | `notou allowances get`           | read           |
| `getWorkspaceUsage`        | `get_workspace_usage` (`billing`)         | `notou usage get`                | read           |
| `getCreditBalance`         | `get_credit_balance` (core)               | `notou credits get`              | read           |
| `getBillingSubscription`   | `get_billing_subscription` (`billing`)    | `notou billing subscription get` | read           |
| `listBillingInvoices`      | `list_billing_invoices` (`billing`)       | `notou invoices list`            | read           |
| `previewBillingPlanChange` | `preview_billing_plan_change` (`billing`) | `notou billing preview-plan`     | read           |
| `previewExtraBrandsChange` | `preview_extra_brands_change` (`billing`) | `notou extra brands preview`     | read           |
| `setCreditCap`             | `set_credit_cap` (`billing`)              | `notou credits set-cap`          | write: account |

## Person only

A key or a token gets `human_confirmation_required` with a link. Give the link to the person.

| Operation                   | MCP tool           | CLI                                  | Class       |
| --------------------------- | ------------------ | ------------------------------------ | ----------- |
| `removeWorkspaceMember`     | none (person only) | `notou members remove`               | person only |
| `revokeConnectedApp`        | none (person only) | `notou connected apps revoke`        | person only |
| `updateConnectedApp`        | none (person only) | `notou connected apps update`        | person only |
| `revokeAgencyClient`        | none (person only) | `notou agency clients revoke`        | person only |
| `disconnectGoogle`          | none (person only) | `notou google connection disconnect` | person only |
| `startPlanCheckout`         | none (person only) | `notou billing checkout`             | person only |
| `changeBillingPlan`         | none (person only) | `notou billing change-plan`          | person only |
| `cancelBillingSubscription` | none (person only) | `notou billing subscription cancel`  | person only |
| `resumeBillingSubscription` | none (person only) | `notou billing subscription resume`  | person only |
| `setExtraBrands`            | none (person only) | `notou extra brands set`             | person only |
| `createCreditTopUp`         | none (person only) | `notou credits top-up`               | person only |
| `startPayPerUseCheckout`    | none (person only) | `notou pay-per-use checkout`         | person only |
