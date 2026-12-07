---
name: cloudgate-build
description: >
  Discover Cloudgate capabilities and coordinate work spanning multiple platform areas,
  including data and tenant administration. Use for general Cloudgate guidance or work
  that does not fit a focused Cloudgate skill.
---

# Cloudgate tools

Cloudgate APIs are workflow graphs: an action (route + HTTP method) plus nodes,
served at /prod|sbx/{projectPath}/{route}. Terminology: surface these to users as
**Controller** and **Action** (= Workflow API). The MCP tools and parameters still
use the legacy names internally (e.g. `list_projects`, `create_endpoint`, `project_id`,
`endpointId`) — keep calling them by those exact names. Action Logs = request logs
(not definitions).

## Focused skills

Choose the skill matching the requested outcome. For work spanning domains, load only
those needed for the task; there is no need to read the entire skill library.

| Objective | Skill |
| --- | --- |
| Building Apps | [cloudgate-build-app](../cloudgate-build-app/SKILL.md) |
| Building APIs | [cloudgate-build-api](../cloudgate-build-api/SKILL.md) |
| Setting Up App SSO | [cloudgate-setup-sso](../cloudgate-setup-sso/SKILL.md) |
| Building Agents | [cloudgate-build-agents](../cloudgate-build-agents/SKILL.md) |
| Security | [cloudgate-security](../cloudgate-security/SKILL.md) |
| Audit Logs | [cloudgate-audit-logs](../cloudgate-audit-logs/SKILL.md) |
| Running Tests | [cloudgate-run-tests](../cloudgate-run-tests/SKILL.md) |
| Monitoring and Alerts | [cloudgate-monitoring-alerts](../cloudgate-monitoring-alerts/SKILL.md) |
| Support | [cloudgate-support](../cloudgate-support/SKILL.md) |
| Building Tech Docs | [cloudgate-tech-docs](../cloudgate-tech-docs/SKILL.md) |

Shared catalog discovery and mutation rules are in
[platform operations](references/platform-operations.md).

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
For identity settings and secret selectors, omit unchanged credentials (or send null)
to preserve them; an explicit empty string clears them. Read current settings and
preserve unrelated fields. Remote database credential changes retain native rules.
Use the dedicated API-key tool for one-time key issuance. The SSO catalog also
returns the new server client secret once on `sso.create` and `sso.rotate`; protect
that issuance response. SSO reads and updates never return stored secrets.

For Postman, discover `postman.convert_collection` and `postman.export_collection`.
Conversion returns a template for `templates.import_templates`; review its warnings.
Postman scripts/authentication helpers are not executed during import. Export accepts
the published controller specs and produces a collection with empty credential variables.

Discovery describes interactive handoffs for MFA, wallet linking and payment checkout. Keep those
authentication/provider flows intact. Internal agent-job, Build, portal and developer
workspace tokens cannot expand their scope through the platform catalog.
If these discovery tools are absent after reconnecting to `/mcp`, the backend still
needs the platform-catalog release; changing the plugin alone cannot add server tools.

## Product development
For SDK selection or integration, read [Cloudgate npm SDKs](references/client-sdks.md).
`@cloudgatedevs/cloudgate-client` provides framework-independent API/auth/WebSockets;
`@cloudgatedevs/cloudgate-app` adds platform APIs and optional owner/AI controls without a fixed UI.
`@cloudgatedevs/cloudgate-client-react` adds the business back office and widgets.
Template types are Business Workspace, Business App, Customer App (mobile web/PWA) and Website;
Business Workspace is internal staff work; Business App combines a customer/operator
experience with a separate protected management area. Both use the business SDK.
Workspace and App are the Business family; keep the flat template card layout.
Distinguish SSO examples from product starters.
use the live catalog for availability and previews. Lightweight owner tools appear
only after owner sign-in through `/backoffice`, never for public visitors or ordinary customers.
Use the exact scoped names and the target app's installed version/docs. SDK choice
is independent of template choice; custom projects need not use the full React shell.
For a new product, app editing, live preview or an app release, begin with
`get_product_build_model` and read [the product lifecycle](references/product-lifecycle.md).
For a new web/mobile app, offer templates as an optional way to build faster,
alongside starting a custom project from scratch. Use `list_product_starters` to
present relevant templates with their demo links or screenshots before asking the
user to choose a template or start from scratch. Do not silently choose the default
starter. If the user already requested a from-scratch project, proceed with that
path without requiring template discovery or selection. Reuse an existing choice;
resuming an existing app does not require choosing again. See the product lifecycle
reference for creation paths and missing-preview handling.
For failed readiness, tool errors or empty discovery, follow the recovery section in
the product lifecycle reference; diagnose and resume the existing app.
Mobile means responsive web with a bottom navigation/action bar, not native apps.
Product tools use isolated cloud Build workspaces; no local checkout or shell is required.
If the model tool is absent, check `discover_cloudgate_tools(feature="product_development")`.
If neither is available, this server needs the product-development release.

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
6. Return the action URL. `ui_navigate` targets an existing Cloudgate agent UI session;
   it does not open an external browser for Codex or Claude.

## Prefer a template when one fits
- list_cookbook_recipes → get_cookbook_recipe → clone_workflow_from_endpoint
  (dry_run first). Skip get_workflow_summary when templateEndpointId is returned.
- Platform templates: list_platform_templates → get_platform_template → import_platform_template.

## Controller databases
Call `get_database_model` before database changes. Cloudgate supports SQLite,
PostgreSQL, MySQL, and SQL Server (remote or Cloudgate-managed). MongoDB is unsupported.

1. Search `list_databases` first, optionally by name and project. Use its **referenceId**:
   SQLite backing-file ID, or the database ID for remote/managed SQL. Legacy `file_id`
   parameters and Database node `FileId` both accept this reference.
2. To create a database, use `create_sqlite_database`, or discover `databases.post`
   in the platform catalog for the full native creation schema. Types are 0=SQLite,
   1=PostgreSQL, 2=MySQL, 3=SQL Server. SQL Server `selfHosted=false` provisions a
   Cloudgate-managed schema. Remote creation registers an existing server/database
   connection; it does not provision remote infrastructure. Never substitute a new
   SQLite file for a requested existing database.
3. Inspect `list_database_tables` and `get_database_table_schema` before writing SQL.
   `create_database_table` uses the native provider to create columns and an Id key.
   `execute_database_sql` accepts provider-native SQL; **only SQLite** CREATE TABLE
   requires `Id INTEGER PRIMARY KEY AUTOINCREMENT NOT NULL`. Never send that dialect
   to PostgreSQL, MySQL or SQL Server. SQL execution requires native workflow read/edit
   permissions and Agent Edit, including previews. Preview does not execute the SQL
   or prove connection access; apply authorized writes with `dry_run=false`.
4. Keep sandbox and production references separate. Re-read the resulting schema.
   For workflow nodes, begin an edit, add the Database node using referenceId, then
   validate and publish only when requested.
5. Backups, imports/exports, connections and table management are discoverable under
   `databases`; each operation retains its native provider limitations and permissions.

The `database_crud.json` platform template remains a shortcut for a new SQLite CRUD API.

## Verification
- Re-read the affected resource and confirm the requested change or result.
- For workflow edits, inspect get_workflow_summary / get_workflow_graph and verify
  nodes and routes. When publication was requested, confirm it succeeded and report
  the action URL; describe an unpublished result as a draft.
- Report any permission limitations or manual follow-ups accurately.
