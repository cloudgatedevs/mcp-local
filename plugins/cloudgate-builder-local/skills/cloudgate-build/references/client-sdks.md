# Cloudgate npm SDKs

Read this when choosing an SDK, integrating Cloudgate into custom source, editing
SDK-backed pages or composing widgets. Template selection and SDK selection are
independent: a from-scratch app can use any appropriate package without copying a template.

## Choose the package and verify its version

| Package | Purpose | Use when |
| --- | --- | --- |
| `@cloudgatedevs/cloudgate-client` | Dependency-free workflow HTTP, hosted IdP auth and WebSocket helpers | Any JavaScript framework, Node.js, or a React app needing only these primitives |
| `@cloudgatedevs/cloudgate-app` | Native platform APIs and optional owner/AI tools without a fixed UI | Customer apps, PWAs, public websites or custom designs |
| `@cloudgatedevs/cloudgate-client-react` | Core client dependency/re-exports plus native platform APIs, React back office, widgets, styles and developer tools | Business Workspace or Business App needs shared management functionality or UI |

"Cloudgate React" / "cloudgate-react" refers here to the business React SDK. Use its exact
scoped npm name; the Cloudgate management application's name is not an SDK import.
Do not impose the full React shell on a custom project or add it merely to call an API.

Before editing, inspect the target app's `package.json`, lockfile, SDK imports and
entry points. Read the installed package's `exports`, type declarations and README
when accessible. Check its peer dependencies when installing/upgrading; do not assume
the app's React/router versions match. Preserve existing versions unless the requested
feature requires an upgrade. A version range in package.json is not the resolved version.

Authoritative references:

- [Core package](https://www.npmjs.com/package/@cloudgatedevs/cloudgate-client),
  [core README/source](https://github.com/cloudgatedevs/client#readme).
- [React package](https://www.npmjs.com/package/@cloudgatedevs/cloudgate-client-react),
  [React README/source](https://github.com/cloudgatedevs/client-react#readme),
  [widget guide](https://github.com/cloudgatedevs/client-react/blob/main/docs/widgets.md).

These repository links track current development, not necessarily the installed
release. Prefer that release's shipped docs/types/catalog; disclose a version mismatch
instead of claiming an unverified API exists. Do not silently install latest to read docs.

In the package split, former core `/react`, `/react/widgets`, `/react/styles.css`,
`/platform`, `/widgets/catalog`, `/widgets/manifest` and `/tailwind` imports move to
`@cloudgatedevs/cloudgate-client-react` with the same suffix. Root API/auth/WebSocket
imports remain on the core package. Inspect older apps before applying this migration.

## Framework-independent integration

Create one shared auth/client pair for the app session, with verified public settings.
This example's `config` is supplied by the app; its variable names are not required
environment-variable names or values to invent:

```js
import { createCloudgateAuth, createCloudgateClient } from '@cloudgatedevs/cloudgate-client';

export async function connectCloudgate(config) {
  const auth = createCloudgateAuth({
    idpBaseUrl: config.idpBaseUrl,
    idpApiUrl: config.apiUrl,
    gatewayUrl: config.gatewayUrl,
    tenancyName: config.tenancyName,
  });
  const api = createCloudgateClient({
    baseUrl: config.gatewayUrl,
    environment: config.environment, // sbx or prod
    auth,
  });
  await auth.init();
  return { auth, api };
}
```

`auth.init()` restores the session or consumes the hosted-login callback; it does
not guarantee the visitor is signed in. Use `auth.login()`, `auth.logout()` and
`auth.subscribe()` for the existing login/session UI and unsubscribe on cleanup.
Passing `auth` enables bearer refresh and one retry after a 401 in supported versions.
The header helper is `auth.authHeader()`; a static captured token becomes stale.

For a real discovered action `/orders/list`, `api.get('/orders/list')` addresses
`<gateway>/sbx/orders/list` when environment is `sbx`. `baseUrl` is the gateway origin;
do not append the environment twice. Leave `basePath` unset for multiple controllers.
If `basePath: 'orders'` is set, call `/list`, not `/orders/list`. Use discovered methods,
routes and request bodies, never the illustrative route without verifying it exists.

The HTTP client offers `get`, `post`, `put`, `patch`, `delete` and `request`, query
`params` and timeout options. It unwraps JSON-string and result/data envelopes;
`raw: true` preserves the envelope. `CloudgateError` exposes `status`, `body` and `url`.

For realtime data, use `createCloudgateWebSockets({baseUrl, environment, auth})`,
then `connect(channel, {onMessage, onStatus})`. Disconnect subscriptions or dispose the
manager on cleanup. IdP is the current default. Basic and anonymous modes must be
explicit and match the channel settings; do not invent credentials or make a private
channel public. Node/SSR and multiple-session apps should pass auth/token resolution
explicitly rather than relying on browser session discovery.

## React platform and UI integration

Create the platform client once, outside component renders:

```jsx
import { createCloudgatePlatform } from '@cloudgatedevs/cloudgate-client-react';
import { CloudgateBackoffice } from '@cloudgatedevs/cloudgate-client-react/react';
import './index.css';
import '@cloudgatedevs/cloudgate-client-react/react/styles.css';

const client = createCloudgatePlatform({
  idpBaseUrl: config.idpBaseUrl,
  apiUrl: config.apiUrl,
  gatewayUrl: config.gatewayUrl,
  tenancyName: config.tenancyName,
  webAppId: config.webAppId,
  environment: config.environment,
  projectPath: config.projectPath,
});
```

The SDK does not read bundler environment variables for you. Preserve the app's
configuration module and published identity resolution; published app/environment
metadata can override local fallback values. `apiUrl` is the native platform API,
`gatewayUrl` is the workflow gateway, and `idpBaseUrl` is the hosted sign-in origin.
Use actual app settings rather than assuming these hosts are identical.

Inside the app's existing React Router, render `CloudgateBackoffice` with `client`,
`metadata`, `navigation` and domain `Route` children. Do not nest another BrowserRouter.
Keep domain pages in app source and use the SDK's shared authentication, profile,
account linking, users/roles, notifications, appearance, analytics, media, SMTP,
payment/wallet and developer functionality where relevant. For a different shell,
compose `CloudgateProvider` with the required auth/settings providers and exported
hooks; inspect provider requirements rather than assuming one provider supplies all.
Use `useCloudgate().client` to access the existing client from a domain page.

For native features, use typed platform clients such as `client.profile.get()`,
`client.users.list({skip: 0, take: 25})` and `client.appearance.get()`. When using
platform APIs without the shared shell, first await `client.initialize()` and handle
the signed-out case. Use `client.gateway.get/post/...` for workflow actions, and MCP
workflow/database tools to create or change the backend. Do not recreate native
platform features as guessed workflow routes. Check installed method signatures.

For a public site plus back office, the shell supports `basePath="/backoffice"`,
`publicHome` and `publicRoutes`. Domain navigation/routes stay relative to the back
office. Keep customer routes inside the shell's website access gate when using its
settings. Menu visibility is not authorization: back-office entry/page grants and
server-side tenant, user and record access still apply.

## Widgets and styling

Import widgets from `@cloudgatedevs/cloudgate-client-react/react/widgets` and shared
CSS from `/react/styles.css` once, after the app's Tailwind utilities. The package
also exports `/tailwind`. Inspect the app's Tailwind/CSS setup before changing it.
Widgets can be used without a Cloudgate client, router or back-office providers.

Use version-matched catalog props, callback shapes, examples and recipes rather than
guessing from similarly named libraries. When the separate SDK widget MCP is connected,
discover `get_widget_guidelines`, `search_widgets`, `get_widget` and `get_widget_recipe`.
These are not operations for `execute_cloudgate_tool`; do not assume the hosted MCP
connection includes them. With an authorized shell in the target project, the
installed CLI provides the same read-only documentation without a network fetch:

```sh
node node_modules/@cloudgatedevs/cloudgate-client-react/src/widgets/cli.mjs version
node node_modules/@cloudgatedevs/cloudgate-client-react/src/widgets/cli.mjs guide
node node_modules/@cloudgatedevs/cloudgate-client-react/src/widgets/cli.mjs search table
node node_modules/@cloudgatedevs/cloudgate-client-react/src/widgets/cli.mjs widget data-table
```

Discover recipe IDs in the catalog before calling `recipe <id>`. The package exports
`/widgets/catalog` and `/widgets/manifest` for programmatic discovery too. Prefer the
SDK's existing widgets when they fit the app, while retaining the user's design choice.

Hosted `read_app_file` excludes node_modules, and `run_app_checks` accepts supported
checks rather than arbitrary shell commands. If installed docs/widget tools are not
accessible, use official version-matched docs through available reading tools and
state any limitation. Do not promise a local CLI ran in a hosted Build workspace.

## Authentication, proxy and verification

Browser apps use app-user IdP bearer sessions. API secrets belong in trusted server
code or Cloudgate's configured per-app gateway proxy, never source or public `VITE_`
settings. Core clients support `appProxy: {tenancyName, webAppId}`; the platform client
can discover proxy settings from app identity. Configure credentials in Cloudgate app
settings. Proxy discovery failure must not become an unsigned/direct fallback.
Native platform/auth calls remain direct; the app proxy applies to workflow requests.
MCP tenant OAuth is not the app user's session and must not be embedded in app code.

After integration, run appropriate existing dependency/build/typecheck/tests and
verify hosted-login return, an actual sandbox workflow call, permission failures and
affected UI at desktop/mobile sizes. Re-read the source revision after lockfile changes.
Installing an SDK does not create workflows, enable a proxy, grant permissions or
publish an app. SDK upgrades and server deployments are separate changes; retain the
normal sandbox, review and release lifecycle.

## Lightweight app integration

`@cloudgatedevs/cloudgate-app` supplies `createCloudgatePlatform`, the native platform
clients and core re-exports, using the same maintained platform source as the business
SDK. Its only dependency is `@cloudgatedevs/cloudgate-client`. It has no widget library,
business shell, router or global theme; React controls are optional peer integrations.
This is a smaller composition, not just a minified copy of the business UI.

```jsx
import { createCloudgatePlatform } from '@cloudgatedevs/cloudgate-app';
import { CloudgateAppProvider, CloudgateOwnerAccess, CloudgateOwnerBar } from '@cloudgatedevs/cloudgate-app/react';
import '@cloudgatedevs/cloudgate-app/styles.css';

const client = createCloudgatePlatform(config); // verified public app settings
// Inside the app's own route handling:
<CloudgateAppProvider client={client}>
  {isOwnerRoute ? <CloudgateOwnerAccess returnPath="/" /> : <><PublicSite /><CloudgateOwnerBar /></>}
</CloudgateAppProvider>
```

Mount the owner entry at `/backoffice`. The hosted login returns there, then redirects
to the public site after verifying owner grants. Both `backoffice.access` and developer
or agents access are required. Role names alone are insufficient. Native APIs enforce
server authorization and linked Cloudgate account access. The owner panel supports
account linking, the hosted AI builder and agent chat. It loads on demand and does not
query agents until opened. Ordinary signed-in customers get no owner controls.
Do not install the business SDK merely to add agents or building to a public site.

The business SDK keeps its widget exports, gallery route, permissions and documentation;
only the **Widget Library menu option** is removed. `CloudgateBackoffice` accepts a
`features` map for analytics, logs, payments, people, messaging, media, branding, settings,
notifications and wallet. Omitted flags preserve existing apps. The new Business
Workspace template enables a focused subset; add modules only when the product needs
them. Feature flags are product scope, never a replacement for authorization.

Inspect the installed versions first. The lightweight package and updated templates
may be in source before npm publication; do not claim an unpublished release is installed.
See [lightweight package source and README](https://github.com/cloudgatedevs/client-react-app).
