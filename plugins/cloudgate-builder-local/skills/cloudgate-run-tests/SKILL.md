---
name: cloudgate-run-tests
description: Run and diagnose Cloudgate app checks, workflow sample requests and recorded API test automations. Use for verification or regression testing; executing tests can have real downstream effects even in sandbox.
---

# Running Tests

Read [platform operations](../cloudgate-build/references/platform-operations.md).
Resolve the app/action, exact source revision or workflow version, environment and
expected behavior. Reuse existing checks and test data before creating new fixtures.

## Choose the test mechanism

- **App source:** inspect scripts and use `run_app_checks` / `get_app_checks` for
  dependencies, build, lint, type checks or supported test/browser tasks. Run package
  installation after dependency changes; record the tested revision.
- **One workflow:** read `get_sample_request_model`, list existing samples, inspect
  method/body/headers and use `run_sample_request`. Identify draft versus published
  sandbox explicitly; do not describe a draft-only result as a published API check.
- **Recorded regression:** read `get_test_automation_model`, inspect automation
  steps, create a replay run, start it and inspect run/step results to completion.
  Creating a Pending run or enqueuing it is not a test pass.

Starting a recording clears that automation's existing steps. Use a new automation
for a new recording unless replacing the old one was requested. Recording captures
gateway traffic; it does not generate traffic by itself. Exercise the relevant URLs
through an available authorized client, stop before its deadline and inspect captured
steps before replay. Match recording/replay environment to the user's request.

## Keep verification meaningful

Sandbox workflows still perform real downstream calls. Inspect payment, email, data
mutation and other side effects before execution; use a safe fixture or ask for missing
authorization where necessary. Do not replay production writes as a default test.

SDK Build sandbox sample runs may bypass IdP Authorize for that authorized test run.
Report `idpAuthBypassed` when present: that result does not validate authentication or
supply an administrator identity. For authentication tests, set `bypass_idp_auth=false`
and use the existing real sign-in/token path. Never remove authorization nodes or
lower permissions to pass. Verify the actual browser/public gateway request separately;
outer API-key/signature requirements can differ from internal sample execution.

Check expected response shape and meaningful state changes, relevant invalid-input
and denied-access cases, not only HTTP 200. Correlate failures using returned session
IDs and masked Action/HTTP logs. Separate a failing assertion from a missing dependency,
permission denial or unavailable runtime. Retry after a specific fix; avoid unbounded
replays or widening the suite without a reason.

Report passed, failed and blocked checks, the tested revision/version/environment,
any authentication bypass and relevant follow-up. A build pass is not end-to-end proof.
