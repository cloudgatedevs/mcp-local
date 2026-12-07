# Cloudgate Builder (Local)

Connects directly to `http://localhost:44301/mcp` using native HTTP and OAuth.
The connection name is `cloudgate-local`, separate from production's `cloudgate`.

## Skills

The plugin includes eleven discoverable skills: one general entry point and ten focused
workflows. The same focused skills ship in the hosted, local and Claude packages.

| Skill | Purpose |
| --- | --- |
| [Cloudgate tools](skills/cloudgate-build/SKILL.md) | Discover capabilities and coordinate work across domains |
| [Building Apps](skills/cloudgate-build-app/SKILL.md) | Build Cloudgate websites, customer apps and PWAs |
| [Building APIs](skills/cloudgate-build-api/SKILL.md) | Build Cloudgate controllers and workflow APIs |
| [Building Agents](skills/cloudgate-build-agents/SKILL.md) | Configure Cloudgate AI agents and their tasks |
| [Setting Up App SSO](skills/cloudgate-setup-sso/SKILL.md) | Register and configure public or server SSO apps |
| [Security](skills/cloudgate-security/SKILL.md) | Review and harden Cloudgate access and security |
| [Audit Logs](skills/cloudgate-audit-logs/SKILL.md) | Investigate Cloudgate activity and entity changes |
| [Running Tests](skills/cloudgate-run-tests/SKILL.md) | Run app checks and Cloudgate API regression tests |
| [Monitoring and Alerts](skills/cloudgate-monitoring-alerts/SKILL.md) | Inspect Cloudgate health and configure alerts |
| [Support](skills/cloudgate-support/SKILL.md) | Investigate tickets and prepare support responses |
| [Building Tech Docs](skills/cloudgate-tech-docs/SKILL.md) | Write technical guides and Cloudgate API docs |

Use a skill directly by its name or describe the outcome naturally. Skills guide the
existing MCP tools; they do not grant permissions or install missing server operations.
The local plugin uses the local server and the hosted plugins keep their hosted connection.
Refresh/update the plugin after these repository changes are published, then start a new
conversation so the client loads the expanded skill list.

## Full Cloudgate access

This plugin uses `/mcp` to expose all tools implemented by the Cloudgate MCP server:
workflows and databases; OpenAPI imports and Auto Proxy; test automation and sample
requests; selectors and code snippets; WebSockets and schedules; metrics and logs;
identity, API keys and security settings; and API documentation. The platform catalog
adds web apps/builds/releases/domains, app store, files and worksheets, AI agents,
support, payments, reports, maintenance, collaboration and tenant administration.

Calls run as your signed-in user in your tenant. Agent Edit, feature permissions,
subscription checks and log masking still apply. Tool availability does not grant
additional permissions. MFA enrollment/recovery, provider checkout and local desktop
actions retain their native interactive flows.

Use `discover_cloudgate_tools` to find feature operations, `get_cloudgate_tool_schema`
for their input contracts, and `execute_cloudgate_tool` to run them. Writes default
to validation without execution; apply authorized changes with `dry_run=false`.
The platform catalog requires the corresponding backend release as well as this
plugin update. If a failed write reports `mayHaveApplied=true`, inspect its state
before retrying. File transfers are bounded at 16 MiB; native limits may be lower.

## Product development

Product development starts with `get_product_build_model`: choose an API, web app or
mobile web app. Templates are an optional way to build faster; you can also start
with your own project from scratch. When you are considering templates, the assistant
presents their demos/screenshots and included features before you choose. An explicit
from-scratch request goes directly to the custom-project path. Both paths use an
isolated cloud workspace for editing, live preview, checks and release preparation.
Mobile uses responsive web with bottom navigation.
The backend and Build runtime must include the product-development release. Linked app
identity, existing permissions and release policies remain required. Browser opening
depends on the client; preview links are the fallback. Browser checks require Playwright/Chromium.

## Cloudgate npm SDKs

The skill includes a [practical SDK reference](skills/cloudgate-build/references/client-sdks.md)
for `@cloudgatedevs/cloudgate-client` (framework-independent API/auth/WebSockets) and
`@cloudgatedevs/cloudgate-client-react` (native platform APIs, React back office and widgets).
It covers imports, configuration, authentication, custom UI, version-matched widget
discovery and verification. SDK choice is independent of template choice. The updated
backend also returns SDK guidance in `get_product_build_model` for clients without this skill.

## Database and identity coverage

The catalog includes key selector creation and restoration, native identity settings,
email configuration, users/roles, and tenant administration. Omitted identity and secret
selector credentials preserve saved values; explicit empty strings clear them.
Database creation supports SQLite, managed SQL Server, and PostgreSQL/MySQL/SQL Server
connection records. SQL uses the selected provider's dialect; MongoDB is unsupported.
Remote connection creation does not provision remote database infrastructure.

## Updating from workflow-only access

Refresh the marketplace, update the plugin, and start a new conversation so the client
reloads its MCP configuration. The installed URL must end in `/mcp`, not
`/mcp/workflow`. For a manually configured connection, change its URL too. Reconnect
and complete OAuth sign-in if prompted. Ask to list schedules or inspect metrics to
check that tools beyond workflows are available. The plugin and connection names
stay the same.

## Prerequisites

- A desktop MCP client with native HTTP and OAuth support.
- Cloudgate API running at `http://localhost:44301` and React client at `http://localhost:5173`.
- OpenIddict enabled with MCP scope support and dynamic client registration at
  `/connect/register`, so the client can register its own OAuth callback URI.
- `App:ClientRootAddress` set to `http://localhost:5173/`.
- Local HTTP allowed in the development environment, as configured by
  `DisableTransportSecurityRequirement`. Keep production on HTTPS.

The native client manages its callback port and credentials. The old `cloudgate-mcp`
client and port 33418 are not requirements for this plugin.

## Install and authenticate

Install/update `cloudgate-builder-local` from this marketplace. Start a new conversation
and ask to list Cloudgate projects. Complete the OAuth sign-in in the browser.

If using a direct Codex configuration instead of the plugin:

```toml
[mcp_servers.cloudgate-local]
url = "http://localhost:44301/mcp"
```

Then run `codex mcp login cloudgate-local`.

## Troubleshooting

Check both `/.well-known/oauth-protected-resource` and
`/.well-known/oauth-authorization-server`. The advertised authorization server and issuer
must both be exactly `http://localhost:44301/`. Rebuild and restart the API after changes.
If registration or sign-in fails, inspect the native client's error and the API logs.
Use the client's connection settings to sign in again; do not clear unrelated credentials.
For HTTPS development, trust the development certificate rather than disabling TLS checks.

After updating from the bridge version, verify the installed `.mcp.json` contains
`type: http` and no `npx` command, then start a new conversation.

Product starters now distinguish Business Workspace, Business App, Customer App and Website.
The two business starters share the business SDK. SSO integration examples and complete
App Store products are presented separately; availability comes from the live catalog.
