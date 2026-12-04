---
name: cloudgate-audit-logs
description: Investigate Cloudgate administrative audit records and entity history to explain who changed what and when. Use for access/change investigations or audit exports; request failures and performance belong to monitoring.
---

# Audit Logs

Read [platform operations](../cloudgate-build/references/platform-operations.md).
Discover `audit` operations in `tenant_admin` and inspect their live schemas. This
workflow is read-only unless the user separately requests a corrective action.

## Choose the evidence

- Administrative activity: discover `audit.get_audit_logs` and filter by the relevant
  time window, user, service/method and exception state.
- Entity changes: discover the entity-history object types, change rows and property
  changes. Use returned type names and change IDs; do not guess internal entity names.
- Gateway requests: use the Action/HTTP log models instead. These record request and
  workflow execution, not a complete administrative audit trail.

Resolve a bounded time range and the user's timezone. Convert to the timestamps
required by the schema and label the timezone in the result. Use available context
for a user/resource; clarify only when ambiguity could point to a different account.
Paginate until the requested window is covered or state the limit reached.

## Explain the sequence accurately

Correlate account, action, entity, timestamp, outcome and before/after values where
recorded. Link or identify the supporting record for important claims. An attempted
operation with an exception is not proof the intended change completed; an absent
record is not proof nothing happened. Report missing retention, permissions, omitted
values or incomplete pages as limitations.

Use account identity and actual recorded actors rather than equating display names,
tenant users and app users. Preserve masking and redact unrelated personal data from
summaries. Audit permissions do not imply permission to unmask gateway payloads.

When an export is requested, discover the relevant audit export operation and verify
its filters, returned file and date range. Use masked/minimized evidence in the
requested destination; do not send reports to others without that instruction.

Return a concise timeline and evidence-backed conclusion, with unresolved questions
separated from findings. Route a requested fix to
[Security](../cloudgate-security/SKILL.md) or the affected resource's build skill;
do not alter logs, roles or settings while investigating.
