---
name: cloudgate-monitoring-alerts
description: Inspect Cloudgate traffic, failures, latency and health, or configure gateway warning thresholds and notification delivery. Use for operational monitoring and alerts; administrative change history belongs to audit logs.
---

# Monitoring and Alerts

Read [platform operations](../cloudgate-build/references/platform-operations.md).
Separate a one-time investigation from a request to create ongoing alerts or reports.
An inspection request does not authorize enabling schedules or sending notifications.

## Inspect the signal

Resolve environment, resource and time range. Read `get_metrics_model` for aggregates,
`get_action_log_model` / `get_http_log_model` for individual failures, and discover
`observability` for health/dependency/system-map reads when relevant.

- `OneDay` means calendar today in UTC, while `LastHour` is rolling. Label the actual
  interval; do not describe a UTC aggregate as an arbitrary local calendar day.
- Separate sandbox and production. Metrics are gateway aggregates; request/HTTP logs
  show execution details. An outbound provider failure and enclosing workflow status
  can differ. Correlate session IDs before declaring a cause.
- Use masked, bounded logs. State denominators and units for error rates/latency and
  distinguish correlation from a confirmed root cause.

## Configure the requested alert

Discover `notifications`, then schemas for `alerts.get`, `alerts.get_all` and
`alerts.post`. Read the existing configuration before editing it. `alerts.post` saves
the warning configuration rather than a generic arbitrary rule: preserve its existing
ID, other thresholds, recipient list and environment flags. Omitting the ID can create
another configuration instead of updating the intended one.

Use the actual supported fields for failure counts/windows, error-rate percentage,
slow-response milliseconds/execution count, timeouts, polling, traffic changes,
output keywords or authentication/workflow failures. Do not promise an unsupported
per-action rule, cooldown, percentile or delivery channel. Clarify missing thresholds,
environment or recipients before enabling delivery; an email list can expose alert data.

Distinguish operational warning settings from user notification preferences and mass
notifications. Do not send a mass notification or provoke a production failure as an
alert test. Re-read settings after an authorized save and verify available alert records.
Report configuration success separately from end-to-end delivery, which requires an
authorized safe trigger and observable delivery evidence.

For an explicitly requested recurring AI report, use
[Building Agents](../cloudgate-build-agents/SKILL.md) and its task schedule/timezone
rules. Native gateway schedules and agent tasks are different resources; choose the
one that implements the requested behavior. Do not create a schedule merely to watch
one build/check finish in the current conversation.

Return the measured condition or configured rule, scope, time window, recipients and
what was verified, with any precise delivery or permission limitation.
