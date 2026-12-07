---
name: cloudgate-build-app
description: Build or change Cloudgate business workspaces, business apps, websites, customer apps and mobile web/PWAs, including SDK integration, previews and releases. Use for frontend product work; API-only work belongs to cloudgate-build-api.
---

# Building Apps

Read [platform operations](../cloudgate-build/references/platform-operations.md),
then [the product lifecycle](../cloudgate-build/references/product-lifecycle.md).
Use `get_product_build_model` for current capabilities and the existing app's readiness.

## Choose the starting point

- Resume the named app and its saved source. Reuse decisions already made in the chat.
- For a new app without a chosen approach, use `list_product_starters` and show the
  relevant template descriptions, requirements and available desktop/mobile previews.
  Offer **Start from scratch** alongside templates as a way to build faster. Omit
  owner-tool screenshots from the template chooser. Do not invent demos or silently
  select a starter. An explicit from-scratch request already chooses that path.
- Distinguish Business Workspace (internal staff workspace), Business App (customer
  or operator experience plus a separate management back office), Customer App
  (mobile web/PWA with lightweight owner tools), and Website (public content).
  The two business starters form the Business family; retain flat template cards.
  Distinguish SSO integration examples from product starters. App Store products include domain workflows/data and are distinct from
  blank starters. Use live catalog availability; never assume a new starter is deployed.
- Both business types use the business SDK with explicit module flags. Customer and
  operator sign-in does not grant management, agent or developer access. Keep domain
  authorization on the server; hiding navigation is not authorization. Preserve the
  app's existing /admin or /backoffice route and use Tailwind for app styling.
- Mobile web/PWA is the default mobile target here. A native iOS/Android request
  requires an explicit runtime/distribution decision; do not claim a web build is native.

## Implement in the existing workspace

Start or resume development, inspect source revision, package files, routing and SDK
providers before editing. Read [Cloudgate npm SDKs](../cloudgate-build/references/client-sdks.md)
for package selection and use the installed version's documentation/types.

- `@cloudgatedevs/cloudgate-client`: framework-independent auth, workflow APIs and WebSockets.
- `@cloudgatedevs/cloudgate-app`: platform APIs and optional owner/AI controls for custom public UI.
- `@cloudgatedevs/cloudgate-client-react`: the business back office and widgets.

Preserve the existing design, framework and user customizations. Cloudgate's supplied
templates use Tailwind themes. SDK choice does not require adopting the business shell.
For lightweight apps, public visitors and ordinary customers have no SDK owner bar.
The Cloudgate access logo leads to `/backoffice`; authorized owners sign in and return
to the public app with the shared SDK tools. Keep customer navigation separate.

Use revision-guarded file edits and the lifecycle's retry/recovery rules. Use native
Cloudgate tools for backend configuration; call real discovered actions from app code.
For new backend behavior, use [Building APIs](../cloudgate-build-api/SKILL.md).

For app-user OpenID Connect, use [Setting Up App SSO](../cloudgate-setup-sso/SKILL.md).
Registering an OIDC partner is separate from installing the SDK or enabling owner access.

## Verify and deliver

Run the relevant dependency/build/type/test checks on the edited revision. Open the
returned preview when the host supports it; verify the main flow, responsive layout
and anonymous/customer/owner states that the change affects. A successful build alone
does not prove browser behavior or authenticated gateway access.

Prepare releases only within the requested scope and preserve native approval rules.
Report the preview URL, implemented behavior, checks and any precise unresolved blocker.
Distinguish source changes and release candidates from a deployed app.
