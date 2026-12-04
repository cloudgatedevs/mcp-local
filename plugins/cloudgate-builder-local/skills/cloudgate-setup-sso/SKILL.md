---
name: cloudgate-setup-sso
description: Set up or troubleshoot Cloudgate app-user SSO for public browser/PWA and confidential server apps, including partner registration, callbacks, scopes and OIDC configuration. Use for Cloudgate as the app's OpenID Provider, not hub/MCP sign-in, SDK owner access or adding Google/Microsoft as upstream providers.
---

# Setting up app SSO

Read [platform operations](../cloudgate-build/references/platform-operations.md).
Discover feature `sso` and read the live schemas before executing its operations.
If the feature is missing, the server needs the SSO MCP release; installing this
skill alone does not add operations. Keep the user's current tenant and connection.

## Choose the app integration

Inspect the app's existing auth library, runtime and callback route. Establish its
exact HTTPS callback for local, preview and production environments as needed.
Ask only for values that cannot be inferred. Never guess a callback or secret.

- Browser, SPA and mobile web/PWA: public client (`confidential: false`), no secret.
- A backend that keeps credentials privately: confidential client
  (`confidential: true`), using authorization code and S256 PKCE plus client auth.
- This is tenant app-user SSO. Hub/MCP OAuth and the SDK owner's `/backoffice`
  sign-in are different flows. An SDK installation alone is not OIDC configuration.
- Prefer the app's existing OIDC library. The Cloudgate `sso-public` and `sso-server`
  templates use `openid-client`; offer them when useful without requiring a template.

## Configure through MCP

| Operation | Purpose |
| --- | --- |
| `sso.get` | Current tenant enablement, provider readiness, discovery URLs and client list |
| `sso.set` | Enable/disable tenant SSO; no-op if already in the intended state |
| `sso.create` | Register a public or confidential partner |
| `sso.update` | Replace an owned client's configuration, including enabled status |
| `sso.rotate` | Explicitly requested confidential-client secret rotation |
| `sso.setup` | Owned client's configuration checks and integration settings; no secret retrieval |

Use `sso.get` first. These operations require Identity Provider Settings permission
and Agent Read; writes also require Agent Edit. They are available to tenant MCP
OAuth connections, not internal Build/job tokens. Never bypass denied permissions.

If provider readiness is false, explain the missing server configuration and stop
dependent registration work. Do not invent an issuer, disable TLS, or change host
signing certificates. Tenant enablement and client enablement are separate. Change
them only as part of the authorized setup; avoid rewriting unchanged policy because
policy changes invalidate outstanding grants.

Reuse a matching registration when appropriate. Create/update takes an `input`
object containing `name`, `enabled`, `confidential`, `redirectUris` and `scopes`.
Updates also require `clientId` and replace the lists: preserve unrelated callbacks
and scopes. Client type and ownership cannot change; use a new registration for a
public/server type change. Native schema and validation remain authoritative.

Callbacks are exact HTTPS URLs, including localhost ports. A registration accepts
1–10 callbacks on one hostname; use separate registrations for different hostnames
(e.g. localhost and the deployed app). No wildcards, fragments or URL credentials.
Use `openid` and only needed claims; `identity_number` is separately opt-in. The
supplied SSO templates request `openid email profile` unless their code is adapted.

Dry-run writes, then apply within the user's requested scope. Dry-run checks shape
and permissions without invoking the action; it cannot prove ownership or business
validity. After an uncertain create/update, re-read before retrying so duplicate
registrations or repeated grant invalidation are avoided.

## Configure the application

Call `sso.setup` with the returned `clientId`. Use its exact registered callbacks,
approved scopes and issuer/discovery information. It reports configuration readiness,
not proof of live sign-in. Resolve the tenancy-name discovery alias to the canonical
numeric issuer and validate that issuer on tokens. Client IDs are opaque: new IDs
contain the tenancy name, legacy numeric IDs work, and tenant renames do not change
issued IDs. Never construct an ID or infer authorization from its prefix.

For the supplied templates, `sso.setup` names the environment variables. Public apps
use `VITE_OIDC_ISSUER`, `VITE_OIDC_CLIENT_ID`, `VITE_CALLBACK_URL`. Server apps use
`OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET`, `APP_ORIGIN`, `SESSION_SECRET`.
Their callback is `/callback`; `APP_ORIGIN` is the HTTPS origin without that path.
Use the issuer value, not the complete discovery-document URL. Rebuild a deployed
browser app when its public build-time environment changes.

Confidential creation/rotation returns `clientSecret` once. Put that value directly
in the authorized private server environment or secret store, never a public/VITE
variable, tracked file, documentation or final report. Reads and updates cannot
recover it. An unknown outcome must be inspected before recovery; do not repeatedly
create clients or rotate an existing app's credentials. Rotation immediately replaces
the previous secret and invalidates grants, so it is not a default troubleshooting step.

Establish the authorized private configuration destination before creating a server
client. If none is available, report that server configuration still needs the
owner's action; do not use a placeholder and claim setup is complete.

## Verify the integration

Re-read configuration, then check discovery/JWKS and run a fresh browser flow from
the app. Generate state, nonce and S256 PKCE per transaction; validate the callback,
ID-token signature, exact issuer, audience, expiry and nonce, and matching UserInfo
subject. Identify accounts by `(iss, sub)`, not email. Login and MFA stay in the
provider's browser flow; there is no MCP tool to redeem browser sessions or impersonate
an app user. Workflow-only login prevents hosted browser SSO.

For a public app, verify token/UserInfo CORS from the exact registered origin.
Confirm relevant denied cases, such as a wrong callback or a disabled client, using
an isolated test registration rather than disrupting a working app. Do not claim
success from dry-run, configuration readiness or a build alone. Report the app,
client type, callback, non-secret configuration, checks and remaining deployment or
manual sign-in steps. App source edits and release actions follow the user's scope.
