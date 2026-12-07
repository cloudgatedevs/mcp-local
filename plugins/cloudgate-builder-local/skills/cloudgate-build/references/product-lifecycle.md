# Build a Cloudgate product through MCP

All Cloudgate changes can run through MCP. Browser opening and rich selection UI are
host capabilities: use them when available and return ordinary links/options otherwise.
Do not claim a browser opened unless the host actually opened it.

## Choose and create

1. Use `get_product_build_model` for current capabilities and permissions. Ask whether
   the user wants an API, web app or mobile web app when that choice is not already clear.
   Ask only for missing product decisions: audience, main user journeys and required integrations.
2. For a new web/mobile app with no starting approach selected, explain: "We can use
   a template to build faster, or start your own project from scratch. Let me show
   you the available templates so you can decide."
   Call `list_product_starters` and present relevant options before asking for a choice.
   Show each option's name, short description, included features and requirements from
   the catalog, plus its `demoUrl` as a clickable preview and its `thumbnail` as an
   image when supported (otherwise link it). Label available App Store examples
   separately. Recommend a fit, but include **Start from scratch** as an equal choice,
   even when there is only one template. Never invent a starter, preview or supported stack.
   If a filtered search has no matches, retry without the filter. If no templates are
   available or discovery fails, explain that templates are unavailable and offer to
   start from scratch; do not treat the catalog as a prerequisite for custom projects.
   If a template has no usable demo or image, disclose that the visual preview is
   unavailable and show its catalog description before asking for a choice.
   Wait for the user's choice of template or from-scratch approach before creating
   resources. A general "build an app" request does not choose the default template.
   An explicit from-scratch request already chooses the custom path: proceed without
   requiring template discovery, preview or another selection. Reuse a choice already
   made in this conversation. Existing apps resume their saved source without choosing again.
   Mobile is responsive web with a bottom navigation/action bar, not native binaries.
3. Follow the chosen creation path:
   - **Template:** create a stable UUID and call `create_product` with the agreed brief
     and exact selected `starter_id`. Reuse the same ID and input on network retries.
     `dry_run` checks argument shape/access, not resource ownership or simulated creation.
     Apply authorized creation with `dry_run=false`.
   - **From scratch:** use live platform discovery and schemas for native project/file
     operations and `apps.create` to create custom source and register a sandbox app
     (`isProduction=false`). Configure its project path and build settings for the
     supported runtime, then use its app ID for development, preview and checks below.
     Do not copy a catalog template or silently substitute the default React starter.
     The current web/mobile `create_product` helper is for copying templates or store
     starters; do not invent a `starterSource="scratch"`, pass a fake starter ID, or
     mislabel the project as API-only to bypass it. Report a missing tool or permission
     specifically rather than claiming Cloudgate requires templates.
   - **API-only:** create the brief with `create_product`; no app template is needed.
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

## Recover blockers and continue the same product

Own the diagnosis and recovery. Explain the next user action in ordinary language;
keep operation names, IDs and correlation IDs in the technical report. A user asking
to build an app should not have to debug the platform or recreate a saved draft.

- Before starting development, inspect the model with the saved app ID. Read
  `development.code`, `requiredAction` and `userActionRequired` when available.
  Older servers return a generic denial: inspect current permissions and app identity
  instead of assuming every 403 means missing account linking.
- `code_editor_permission_required`: identify the missing tenant permission and the
  administrator action. App Admin and tenant Code Editor are separate permissions.
- `developer_link_required`: first use the authorized start-development operation once.
  Current servers resolve the authenticated tenant account through the existing Hub
  identity service and persist its link. A current tenant Admin receives the app Admin
  role; ordinary users keep their role. Readiness checks themselves do not mutate users.
  Recheck after starting. If resolution still fails, explain that the app sign-in must be connected to the
  Cloudgate account used by MCP. Guide the user to the existing app profile's account
  linking flow. Use a returned or verified destination; never invent a link, mint a
  linking ticket, set linked-user IDs, or substitute another identity. An Admin role
  alone does not establish this account link.
- `app_development_access_denied`: inspect the current app user, role permissions and
  app state through discovered native operations. Confirm the exact intended user;
  a name match alone is not identity proof. If the user authorizes promotion, use the
  existing appropriate role via app user management: read the user, preserve unrelated
  fields, omit unchanged credentials, dry-run, apply, and read back the role. Do not
  grant every User developer access or silently promote users merely to pass a test.
- After recovery, recheck readiness and resume the same product/app. A successful
  role write is not proof of development access. Preserve unresolved blockers.

If a focused read fails unexpectedly or returns an implausibly empty catalog, obtain
its equivalent catalog schema and make one equivalent read with absent optional
arguments omitted. For example, products.model and products.starters accept {}.
Report a focused-tool/catalog discrepancy as a platform bug; continue through the
working documented operation when it preserves the same authorization and semantics.
For writes, inspect resource state first when mayHaveApplied is true, and retain the
original operation ID and identical payload. Never blindly retry or duplicate apps.

For source errors, inspect current files and bounded logs, make a minimal revision-
guarded fix and rerun the failing check. Missing runtime capability or a reproducible
server error requires a platform fix, not weaker authentication or fabricated success.
If authorized source/deployment access is available, implement and test that fix;
otherwise retain a concise reproducible report and the precise operator action.
Distinguish a committed/pushed fix from a deployed and live-verified fix. Continue
independent authorized work while awaiting a required sign-in or deployment, then
resume the interrupted check. Report passed, failed and blocked stages separately.

## Develop and preview

Use `start_app_development` for the app ID, then `get_app_development` until ready.
Build must be enabled and its runtime image must include product development support.
Developer access requires an active app account linked to the signed-in Cloudgate
account, with the existing app developer role and Code Editor permission. Report the
specific recovery action if startup fails; use the recovery section above.

Inspect `list_app_files`, `read_app_file` and `search_app_code` before changing code.
Read package.json, entry points, routing and SDK setup. Preserve SDK providers, login,
existing routes and user customizations. Use native workflow/database/identity/settings
tools for backend work; use the app's SDK for platform functionality where it applies.
Before integrating SDK APIs or widgets, read [Cloudgate npm SDKs](client-sdks.md) and
the target package's version-matched documentation. It explains the core versus React
packages, configuration, platform/workflow calls, authentication and widget discovery.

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

## Sandbox and production versions

Use readable app addresses. New products default to `<name>-sandbox` with a numeric
suffix on collision. Discover `products.create` for an optional `appSlug`; check an
explicit choice with `apps.check_slug`. Do not rename a published URL without rebuilding
its login return URL and verifying sign-in; existing links may stop working.

Use **one shared source project**, with separate sandbox and production deployment apps.
Create the production app using `apps.create` with `isProduction: true` and its own
readable `appSlug`, but reuse the sandbox app's `projectPath` and `publishPath`.
Do not copy code into a second folder or create a second starter. For Git, connect the
same repository and use the tested commit through the designated release branch.
Record the sandbox ID in `product.appId` and the production ID using
`products.update.productionAppId` (discover the live schema first). On older servers,
record the production ID in the product brief. Creating an app reserves its address;
it does not publish it.

Prepare and test the sandbox candidate first so the reviewed source is saved to the
shared project. Start or refresh the production workspace from that source. Compare
its revision with the tested sandbox revision before preparing production. Existing
workspaces can be stale: inspect Changes and resolve conflicts without overwriting
newer edits. After automatic SDK or lockfile updates, compare the final candidate's
revision again and rerun affected checks if it changed. Never silently promote a
different revision from the one tested.

Release builds use isolated immutable snapshots of the same source and inject the
target app's ID, published return URL and `sbx` or `prd` API environment. Inspect scripts
and choose a production build for production, not `build:dev`. Configure production
identity, roles, controller scope, workflow releases and database bindings separately
through native tools. Do not copy sandbox credentials or assume shared code means
shared data. Editing source does not change either live app until explicitly released.

Review dependency findings and approval requirements, release the production candidate,
and verify login and CRUD at its published URL. Retain the sandbox version and report
both URLs, release versions and source revisions. Never describe a candidate as live.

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

## Four experience types

Choose by the primary audience and whether a separate management area is needed.
The logical families are Business (Workspace or App), Customer App and Website.
Keep existing flat, side-by-side template cards; taxonomy does not require grouped
sections or a new selection step.
Keep SSO examples in a separate Integrations section. `starterKind` and `templateGroup`
identify catalog grouping; preserve IDs and read live availability before selecting.

| Type | Audience and scope | SDK |
| --- | --- | --- |
| Business Workspace (`react-template`) | Staff dashboards, operations, shop/LMS management; a focused back office with optional modules | `@cloudgatedevs/cloudgate-client-react` |
| Business App (`business-app`) | A customer or operator experience plus a separate protected management area; the main app may be public or require sign-in | `@cloudgatedevs/cloudgate-client-react` |
| Customer App (`customer-app`) | Customers and members; mobile web/PWA, browsing, accounts and app navigation | `@cloudgatedevs/cloudgate-app` |
| Website (`website`) | Public visitors; portfolios, business pages, events and wedding RSVP | `@cloudgatedevs/cloudgate-app` |

Business Workspace is staff-first with public pages disabled by default. Business App
combines an app experience (including private operator tools like POS) and a protected
back office. Both share the business SDK and select modules explicitly. The lightweight
Customer App and Website do not acquire management pages just because users sign in.

These describe experience types, not ready-made shops, courses or RSVP backends.
App Store products are complete domain applications; label them separately from blank
starters. Do not copy every store module into the generic Business App starter.
Use cases do not add catalog types. Native iOS/Android binaries are outside this first version.
The live catalog is authoritative: show only entries it returns. Present audience,
included features, optional features, requirements and available desktop/mobile previews
before choosing. A screenshot is not a live demo. Missing previews do not justify creating
an app. Keep **Start from scratch** alongside these optional shortcuts.

Public visitors to lightweight apps see no Cloudgate bottom bar. Owners navigate to
`/backoffice`, sign in, and return to the public site with the owner bar. Customer login
alone does not enable owner tools. Customer App's own mobile navigation is separate.
