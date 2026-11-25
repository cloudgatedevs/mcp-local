# Build a Cloudgate product through MCP

All Cloudgate changes can run through MCP. Browser opening and rich selection UI are
host capabilities: use them when available and return ordinary links/options otherwise.
Do not claim a browser opened unless the host actually opened it.

## Choose and create

1. Use `get_product_build_model` for current capabilities and permissions. Ask whether
   the user wants an API, web app or mobile web app when that choice is not already clear.
   Ask only for missing product decisions: audience, main user journeys and required integrations.
2. For web/mobile, call `list_product_starters` and recommend a blank starter and relevant
   examples with their demos, requirements and included features. Mobile uses the same
   React/Vite pipeline and a bottom navigation/action bar; no native binaries or app-store submission.
3. Create a stable UUID and call `create_product` with the agreed brief. Reuse the same
   ID and input on network retries. `dry_run` checks argument shape/access, not resource
   ownership or a simulated creation. Apply authorized creation with `dry_run=false`.
4. For App Store starters, discover `products.create`, obtain its schema and use
   `starterSource="store"`. Inspect `apps.get_app_readiness` first. Present required terms
   and acknowledgements; do not fabricate acceptance. Product creation copies a draft
   and configures a sandbox app. `apps.deploy_app` is a deployment flow, not draft creation.
5. An API product initially stores the brief. Create its controller/workflows with the
   focused tools, then use `products.update` to attach accessible controller IDs. Use
   the product's current revision for updates. Attach additional app/backend resources
   as they are created; preserve unrelated references.
6. If creation reports `mayHaveApplied`, inspect `get_product` and native app/source
   state before retrying. A product left in `creating` reserves its source folder;
   recover existing resources and attach them using `products.update`. Do not recopy
   a template over partially created or customized source.

## Develop and preview

Use `start_app_development` for the app ID, then `get_app_development` until ready.
Build must be enabled and its runtime image must include product development support.
Developer access requires an active app account linked to the signed-in Cloudgate
account, with the existing app developer role and Code Editor permission. Report the
required account-linking action if preflight fails; do not change identity or grant roles
to get around it.

Inspect `list_app_files`, `read_app_file` and `search_app_code` before changing code.
Read package.json, entry points, routing and SDK setup. Preserve SDK providers, login,
existing routes and user customizations. Use native workflow/database/identity/settings
tools for backend work; use the app's SDK for platform functionality where it applies.

`edit_app_files` accepts an array of `{path,content}`, `{path,base64}` or
`{path,delete:true}` against an exact source revision. It supports 40 files per batch,
2 MiB per file and 8 MiB total. Use a unique edit operation ID; reuse it only with the
same payload when retrying. Stale revisions require rereading and merging. Credentials,
dotenv, Git metadata and generated output are excluded from file tools. Configure
credentials through native settings, never by putting them into source.

For mobile, inspect `products.mobile_shell` for an accessible React shell and safe-area
CSS. Integrate it into the actual router and screens using source edits; the preset
itself does not alter the app. Use 3–5 meaningful actions, visible active state and
appropriate content padding. Preserve an existing bottom menu when it already fits.

Call `get_app_preview` after readiness. Open the returned one-use URL within its expiry
using the client's browser capability, or present a link. Mobile returns a suggested
phone viewport; the client must apply that viewport. A full browser window does not
automatically become phone-sized. An open development preview updates through Vite.
Release previews are fixed snapshots and do not provide live editing.

Use `products.keep_alive` during active work and `products.stop_development` when done.
Use `products.logs` for development errors. `products.undo_edit` restores an edit's
checkpoint only when later changes do not conflict. Saved product state survives chats;
use `list_products` and `get_product` to resume, then inspect current live workspace state.

## Verify

Run `run_app_checks` against the current revision and poll `get_app_checks`. Supported
checks are named build/lint/typecheck/test scripts and a fixed `browser` smoke check.
They execute inside the app container, have bounded output and a ten-minute timeout.
After package.json edits, use the `dependencies` task to reconcile dependencies and the
lockfile, then read the updated source revision before running build/test checks.
Use `products.cancel_check` for a stuck check. Failed, interrupted, timed-out and stale
results are not passes. Check `matchesCurrentRevision` before using a result as evidence.

The browser check requires Playwright and Chromium in the project runtime. It checks
the local preview at desktop and phone sizes, page errors and horizontal overflow.
Missing browser dependencies are a failed prerequisite, not a skipped success. Project
tests must cover authenticated business journeys, denied access, form errors, API
behavior, bottom-bar overlap, keyboard behavior and mobile navigation. Use actual
workflow/sample-request tools to exercise backend actions in the intended environment.
Do not equate an isolated source workspace with an isolated database: inspect sandbox
API keys, workflow bindings and database references before tests or SQL mutations.

## Prepare and publish

1. Use `get_app_changes` and review the exact revision. For Git-connected apps inspect
   `products.git_status`, use `products.git_operation` to follow the designated branch
   and commit workflow, and retain the returned Git review. Do not bypass Git with upload publication.
2. Run relevant checks on that revision. Record app/backend dependencies and any database
   migration/recovery steps in the product brief. Database rollback is separate from app rollback.
3. `prepare_app_release` creates an immutable candidate. For Git, discover
   `products.prepare_release` and supply its Git review object. Reuse the release
   operation ID for an identical retry. Poll `products.release_status` and native build
   status until candidate preparation succeeds.
4. Inspect native `apps.get_release_review`/`apps.get_release_overview` and workflow
   release state. Publish only within the user's existing authorization. Follow the
   tenant's actual approval rules and permissions; candidate creation is not approval.
   An approval operation may publish when native rules allow it—inspect its schema.
5. Release compatible backend versions and frontend in the reviewed sequence using
   native operations. App releases do not automatically release workflows, and the
   overall product release is not atomic. Inspect state after a partial failure before retrying.
6. Verify live URLs and core user journeys, then report the app/workflow versions and
   any unresolved checks. Later rollback follows existing native release policy and
   does not automatically reverse database changes.

Never report a draft, running check, candidate, or requested approval as a deployed product.
