---
name: cloudgate-security
description: Review or change Cloudgate authentication, API keys, roles, origins, IP access and threat defenses. Use for an explicit security assessment, access-control problem or hardening task, not every ordinary app or API edit.
---

# Security

Read [platform operations](../cloudgate-build/references/platform-operations.md).
Establish the tenant, affected app/controller and environment. A request for a review
starts with reads and findings; it does not authorize changing tenant-wide controls.

## Inspect the relevant protection

| Area | Start with |
| --- | --- |
| Workflow caller identity | `get_idp_authorize_model`, `analyze_workflow_user_identity` |
| API keys | `get_api_key_model`, key metadata and validation settings |
| Tenant threat defense | `get_under_attack_model`, configuration, blocks and `run_threat_scan` |
| Controller IP rules | `get_ip_access_model` and the specific controller's rules |
| Allowed origins | `get_origin_validator_model` and current origin rules |
| App-user SSO integrations | [Setting Up App SSO](../cloudgate-setup-sso/SKILL.md), discover `sso` |
| App users and roles | discover `app_identity` and inspect the relevant schemas |
| Tenant users and roles | discover `tenant_admin` / `security`; these are separate from app identities |

Read only the applicable area. For suspected changes by a user, use
[Audit Logs](../cloudgate-audit-logs/SKILL.md). For incident frequency and symptoms,
use [Monitoring and Alerts](../cloudgate-monitoring-alerts/SKILL.md).

## Findings and scoped fixes

Tie each finding to observed configuration or evidence, affected scope and a practical
fix. Separate confirmed vulnerabilities from incomplete coverage or recommendations.
Do not infer that a threat-scan recommendation proves malicious intent.

For authorized remediation, retain current values for recovery, preview the exact
change, apply and re-read. Tenant-wide blocks differ from controller IP rules;
lockdown rejects traffic except its operator allowlist. Confirm that the intended
scope and operator access are preserved before an availability-affecting change.
Do not turn on lockdown, revoke keys or block suggested IPs merely to produce a clean report.

Keep authentication, certificate validation, release approvals and log masking intact.
Do not solve a 401 by making a private action anonymous, putting server secrets into
browser code, or promoting every app user to an owner. Use the existing identity flow
and distinguish tenant Code Editor permission, app role and account linking.

MFA enrollment/recovery and credential changes retain their native interactive flow.
Issue new API keys only when requested, using the dedicated one-time issuance tool;
do not include secret values in the final report or source files.

Verify allowed and denied behavior relevant to the fix, preferably in sandbox without
real external effects. Report what was inspected, changes made, evidence and remaining
gaps. Do not label the entire tenant secure based on a limited check.
