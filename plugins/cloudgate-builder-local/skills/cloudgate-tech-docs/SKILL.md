---
name: cloudgate-tech-docs
description: Create or update Cloudgate API references, SDK integration guides, architecture notes and technical runbooks from verified code and platform behavior. Use for technical documentation, including Docs Builder pages; documentation alone does not authorize deployment.
---

# Building Tech Docs

Read [platform operations](../cloudgate-build/references/platform-operations.md).
Resolve the audience, scope and intended destination from the request and existing
project: repository documentation, a draft in chat, or Cloudgate Docs Builder. Do not
move an internal runbook into public API docs by default.

## Ground the document

Inspect relevant source, installed SDK version/docs, workflow graphs, routes,
schemas, existing pages and verified examples. For SDK guidance, read
[Cloudgate npm SDKs](../cloudgate-build/references/client-sdks.md). Distinguish the
framework-independent client, lightweight app SDK and business React shell.

Describe actual prerequisites, authentication/permissions, environment, inputs,
outputs and failure behavior. Use returned gateway URLs and scrubbed examples;
do not expose tokens, credentials or customer payloads. Label illustrative requests
as examples and untested behavior as unverified. Documentation work does not require
executing a side-effecting API merely to obtain a prettier response example.

## Update the right destination

For repository docs, follow the existing organization and requested format, use
relative project links where useful, and verify imports, commands and referenced files.
Keep deployment/credential requirements explicit without placing secrets in the text.

For Cloudgate Docs Builder, call `get_documentation_model` first and inspect existing
chapters/pages. Use the native page/content/widget shapes; preserve unrelated IDs,
order, branding and navigation.

- **A page edit:** `list_doc_chapters` -> `get_doc_page` -> `update_doc_page`, preview
  and apply the requested incremental change. Read the current sections/widgets first.
- **New manual pages/chapters:** discover `documentation`, inspect the exact schemas
  and destination IDs, then create the requested material without replacing the book.
- **Generated controller API docs:** resolve the intended public controller before
  `get_api_documentation_plan`. Generation includes published public actions and
  replaces that controller's same-named chapter while preserving other chapters.
  Show which chapter and manual content would be replaced. Use incremental editing
  when regeneration is not needed. Do not set `confirm_apply=true` unless the user
  has explicitly authorized that replacement; follow the live tool's confirmation
  rules and explain this concrete effect when confirmation is missing.

Use existing saved sample requests for request widgets. A new sample or test run is
a separate operation with its own side effects; use
[Running Tests](../cloudgate-run-tests/SKILL.md) only when verification requires it.

## Review and hand off

Re-read saved pages or inspect the file diff. Check links, headings, code blocks,
parameter types and examples against their source. Distinguish planned architecture
from deployed behavior and sandbox examples from production instructions.

Return the document/page location, scope and validation gaps. `ui_navigate('/docs')`
targets an existing Cloudgate agent UI session; it is not proof the host browser opened.
Do not claim publication or send documentation to another audience unless requested
and actually completed.
