# Working through Cloudgate MCP

Use the active Cloudgate connection supplied by this plugin. Tool prefixes vary by
client. Keep the selected tenant and environment; do not switch identities or
connections to work around denied access. OAuth credentials belong to the client,
not skill files, prompts or app source.

## Discover, inspect, apply

1. For platform operations, call `discover_cloudgate_tools` with the relevant feature
   or search term. Follow `nextSkip`; a partial page is not the complete catalog.
2. Obtain `get_cloudgate_tool_schema` for each selected operation. Preserve named
   argument wrappers, including `input`, and use returned IDs and enum values.
   Operation examples in skills are discovery leads, not a substitute for the live schema.
3. Execute reads through `execute_cloudgate_tool`. For a write, inspect the current
   resource, preserve unrelated fields, and validate with `dry_run=true` first.
   Dry-run checks shape and permissions; it does not simulate the change or establish
   resource ownership, business validity, delivery or runtime success.
4. Apply with `dry_run=false` within the user's requested scope and existing
   authorization. Preparing, reviewing, sending, enabling recurrence, publishing,
   and approving a release are distinct actions. Ask only for missing decisions or
   authorization the requested action actually needs; do not ask again for an
   already authorized change. Native approval and feature-permission gates still apply.
5. Re-read the affected resource and verify the relevant outcome. If a failed write
   reports `mayHaveApplied=true`, inspect state before retrying; preserve operation
   IDs and identical payloads where the operation supports idempotent retries.

Focused workflow, metrics, logs, testing and documentation tools remain useful;
read their corresponding model before using that domain. A direct tool uses its own
schema and dry-run/confirmation fields, not the generic catalog wrapper.

Keep secrets and unrelated personal data out of reports. Preserve log masking and
never write redaction placeholders back as credentials. Omit unchanged secrets;
for identity settings and secret selectors, explicit empty strings clear values.
File transfers are bounded at 16 MiB and native limits can be lower.

If discovery is unavailable, check the plugin's existing `/mcp` connection and backend
capabilities. A skill cannot install server operations or grant permissions. Report
the specific missing capability and continue useful permitted work. Distinguish a
saved draft, queued task, completed check, approved release and live verified result.

SSO has a deliberate one-time issuance response: `sso.create` (confidential apps)
and `sso.rotate` return the new client secret so the authorized app can be configured.
Keep it in private server configuration; ordinary reads/updates stay secret-free.
See [Setting Up App SSO](../../cloudgate-setup-sso/SKILL.md) for the complete flow.
