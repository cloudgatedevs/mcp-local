---
name: cloudgate-build-api
description: Create or modify Cloudgate controllers, API actions and workflow graphs, including database and external-service integrations. Use for backend APIs, not frontend-only design or documentation-only requests.
---

# Building APIs

Read [platform operations](../cloudgate-build/references/platform-operations.md).
Cloudgate's user-facing terms are **Controller** and **Action**; tools retain names
such as `project_id`, `endpoint_id`, `list_projects` and `list_endpoints`.

## Resolve the contract and existing resources

Identify the intended controller/action, method, inputs, response, caller identity
and sandbox/production target from the request and live state. List existing resources
before creating duplicates. Read `get_workflow_execution_model` and the action graph.
Use an existing cookbook or platform template when it fits the requested API; inspect
its structure first. OpenAPI imports use `get_import_agent_model` and an import preview.

## Edit safely without replacing unrelated behavior

- Check `get_workflow_edit_state`; use `begin_workflow_edit` for a published-only
  action. An authorized edit does not require making a duplicate controller.
- Prefer structured `add_*_workflow_node` tools. Discover valid node types rather
  than inventing MarketIds, scripts or graph fields.
- For a full graph update, fetch `get_workflow_graph(include_scripts=true)`, retain
  a recovery copy, preserve branches, SQL, scripts and bodies, then run
  `validate_workflow_json` before `update_endpoint`. A slim inspection graph is
  insufficient for replacement. Do not overwrite structured edits with a stale graph.
- For data, read `get_database_model`, search `list_databases`, and inspect tables
  and schema. Use `referenceId` with the selected provider. SQLite, PostgreSQL, MySQL
  and SQL Server have different dialects; do not impose SQLite syntax on remote SQL
  or replace an existing database with a new one. Remote registration is not provisioning.
- Preserve caller authorization and server-side secrets. Follow the identity model
  for IdP-authorized actions; do not trust a user ID supplied in a body/query as the
  authenticated identity. Do not remove authentication to make an integration test pass.

## Exercise the intended contract

Use [Running Tests](../cloudgate-run-tests/SKILL.md) for saved sample requests,
authentication checks and repeatable tests. Cover the relevant successful, invalid-input
and denied-access cases without triggering unrequested external actions.

Publish an authorized draft through the native tool. Publishing to the shared sandbox
and preparing a production candidate are different outcomes: an awaiting-review
production release need not stop sandbox verification. Inspect actual release state
and complete required approval flows before claiming production is live.

Return the verified action URL, environment, behavior and checks. Use returned gateway
URLs, including tenant/controller segments, rather than assembling a guessed URL.
For a product spanning app and API, attach the actual controller IDs through the
[product lifecycle](../cloudgate-build/references/product-lifecycle.md).
