---
name: cloudgate-build
description: >
  Build and manage Cloudgate APIs and platform resources through the Cloudgate MCP.
  Use for Cloudgate workflows, apps, data, operations, app identity,
  support, payments, and tenant administration.
---

# Cloudgate tools

Cloudgate APIs are workflow graphs: an action (route + HTTP method) plus nodes,
served at /prod|sbx/{projectPath}/{route}. Terminology: surface these to users as
**Controller** and **Action** (= Workflow API). The MCP tools and parameters still
use the legacy names internally (e.g. `list_projects`, `create_endpoint`, `project_id`,
`endpointId`) — keep calling them by those exact names. Action Logs = request logs
(not definitions).

## Connection and scope
- This plugin connects to `http://localhost:44301/mcp`, which exposes the full Cloudgate MCP tool
  catalog through one connection named `cloudgate-local`.
- Sign in through the MCP client's OAuth flow. The client manages bearer tokens and
  refresh; do not ask users for internal agent-job tokens or signing keys.
- Requests run as the signed-in user in their tenant. Agent Edit and feature-specific
  permissions still apply. Report permission errors without trying another identity.
- Discover tools from the active connection; client prefixes can differ. Scoped routes
  such as `/mcp/workflow` and `/mcp/data` are optional for deliberately narrower setups.
  If an older installation only shows workflow tools, update the plugin or configure
  `/mcp`, then reconnect. A skill cannot expand a client's configured tool catalog.
- Use live discovery as the capability source. Do not invent operation names.
  Worksheets are available in the platform catalog; retired Data Tables tools are unrelated.

## Platform discovery and execution
For web apps, worksheets, files, AI agents, app identity, support, payments, reports,
maintenance, collaboration, or tenant administration, start with
`discover_cloudgate_tools`. It returns feature names and paginated operation names.
Follow `nextSkip` when more results are available.

1. Filter discovery by feature or search; do not invent an operation name.
2. Call `get_cloudgate_tool_schema(operation)`. Preserve named parameter wrappers
   such as `{"input": {...}}` in `arguments_json`.
3. Call `execute_cloudgate_tool(operation, arguments_json, dry_run=true)`.
   Reads execute immediately. For writes this validates arguments and permissions
   without invoking the action; it does not check resource ownership or simulate
   business changes.
4. Apply authorized writes with `dry_run=false`. Native tenant/resource checks,
   validation, approval gates and feature permissions still apply.
5. Check the result. If `mayHaveApplied=true`, inspect the resource before retrying.

Tenant administration includes users, roles, permissions, organizations, audit,
settings, branding and gateway options. App identity/users are separate from tenant
users. Use the returned schema to distinguish them.

File parameters take `fileName`, `contentType` and `base64`; native uploads that
read multipart files directly accept `__files`. Uploads/downloads are bounded at
16 MiB and native limits can be lower. Paginate large reads. Credentials in responses
are redacted: do not send redaction placeholders back as updated credentials.
Use the dedicated API-key tool for one-time key issuance.

For Postman, discover `postman.convert_collection` and `postman.export_collection`.
Conversion returns a template for `templates.import_templates`; review its warnings.
Postman scripts/authentication helpers are not executed during import. Export accepts
the published controller specs and produces a collection with empty credential variables.

Discovery describes interactive handoffs for MFA and payment checkout. Keep those
authentication/provider flows intact. Internal agent-job, Build, portal and developer
workspace tokens cannot expand their scope through the platform catalog.
If these discovery tools are absent after reconnecting to `/mcp`, the backend still
needs the platform-catalog release; changing the plugin alone cannot add server tools.

## Choose the relevant domain
Load only the model/reference tools needed for the user's task, then use that domain's
live tools and schemas. These model tools describe supported operations and constraints.

| Task | Start with |
| --- | --- |
| Controllers, actions, workflow graphs | `list_projects`, `list_endpoints`, `get_workflow_execution_model` |
| Databases and SQL | `get_database_model` |
| OpenAPI imports and Auto Proxy | `get_import_agent_model`, `get_auto_proxy_model` |
| Test automation and sample requests | `get_test_automation_model`, `get_sample_request_model` |
| Selectors and code snippets | `get_selector_model`, `get_code_snippet_model` |
| WebSockets and schedules | `get_web_socket_model`, `get_schedule_model` |
| Metrics and request logs | `get_metrics_model`, `get_action_log_model`, `get_http_log_model` |
| Identity and API keys | `get_idp_authorize_model`, `get_api_key_model` |
| Threat protection, IP rules, and origins | `get_under_attack_model`, `get_ip_access_model`, `get_origin_validator_model` |
| API documentation | `get_documentation_model` |

For non-workflow tasks, work directly with the relevant domain; creating or publishing
an action is unnecessary. Ordinary log tools preserve masking. Use an unmasking tool
only for an explicit request and with the required Masked Endpoints permission.

## Workflow editing
- ALWAYS use live MCP tools for workflow work; NEVER guess graph JSON.
- Prefer structured node tools (add_request_workflow_node, add_function_workflow_node,
  add_database_workflow_node, remove_workflow_node) over hand-editing graph JSON.
- For a full-graph update, fetch get_workflow_graph(include_scripts=true), keep the
  complete export for recovery, and preserve unrelated nodes, SQL, scripts and bodies.
  Slim inspection graphs omit content and cannot be used as update payloads.
- NEVER invent nodes[] or MainScript. ALWAYS validate_workflow_json before update_endpoint.
- Draft-only: if editState.isPublishedOnly, call begin_workflow_edit (or ask the user
  to click Edit Workflow) before any mutation.
- Use dry_run=true where supported and review the proposed changes before applying.
  Apply within the user's authorized scope; seek confirmation for destructive changes
  or publication when the user has not already authorized them.
- Mutating tools need Agent Edit permission; on agent_edit_required, report the limitation and continue with permitted reads.

## Build a new controller (happy path)
1. list_projects — does the controller exist? If not, create_project.
2. create_endpoint (or create_hello_world_get_endpoint to bootstrap).
3. begin_workflow_edit, then add_*_workflow_node to wire request/function/database steps.
4. For a full-graph replacement, validate_workflow_json → update_endpoint. Structured
   node tools already save the draft; do not overwrite it with a stale graph.
5. publish_endpoint when publication is authorized, using its live confirmation schema.
6. ui_navigate(/flows/workflows/{endpointId}) so the user lands on the result.

## Prefer a template when one fits
- list_cookbook_recipes → get_cookbook_recipe → clone_workflow_from_endpoint
  (dry_run first). Skip get_workflow_summary when templateEndpointId is returned.
- Platform templates: list_platform_templates → get_platform_template → import_platform_template.

## SQLite controller databases
Cloudgate stores controller databases as SQLite files. Workflow **Database nodes** use
`fileId` (not databaseId). Call `get_database_model` before your first DB mutation.

1. `list_databases(project_id)` — see existing databases (id + fileId).
2. `create_sqlite_database(project_id, name, dry_run=true)` → review → `dry_run=false`.
   Returns **fileId** — keep it for all later table/SQL/node steps.
3. Schema (pick one):
   - `create_database_table(file_id, table_name, columns_json, dry_run)` — **Id is auto-added**
     if omitted; column JSON example: `[{"name":"Email","type":"TEXT"}]`
   - `execute_database_sql(file_id, sql, dry_run)` — CREATE TABLE must include
     `Id INTEGER PRIMARY KEY AUTOINCREMENT NOT NULL` explicitly.
4. `list_database_tables(file_id)` — verify tables before wiring the workflow.
5. `begin_workflow_edit` → `add_database_workflow_node(file_id=…)` → validate → publish.

**Shortcut:** `import_platform_template(project_id, "database_crud.json", dry_run)` clones a
full CRUD API with database + nodes already wired.

## Verification
- Re-read the affected resource and confirm the requested change or result.
- For workflow edits, inspect get_workflow_summary / get_workflow_graph and verify
  nodes and routes. When publication was requested, confirm it succeeded and report
  the action URL; describe an unpublished result as a draft.
- Report any permission limitations or manual follow-ups accurately.
