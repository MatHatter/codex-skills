---
name: overnight-testing
description: Use for overnight or extended QA sessions, particularly AlphaLion Markets paper trading, end-to-end testing, defect fixes, regression runs, and resumable testing reports.
---

# Overnight testing

## Make the work visible and silent

When only regression tests are running, start the update with this exact standalone line. Repeat it in every progress or ETA update while that remains the only activity, including when a conversation switches to monitoring a running suite.

WARNING: REGRESSION TESTING ONLY

Identify the current activity in plain language. Distinguish investigation, product fixes, test tooling, new end-to-end scenarios and regression checks. If a test is mocked or offline, say so. Never count a runner change as a product fix.

Run silently by default. Before launching, mute only dedicated test browser processes or contexts, suppress test application audio, terminal bells, speech and notification sounds, and use silent text updates. Use a dedicated Chromium process with --mute-audio where supported. Keep real order and risk logic intact. Verify the mute setting before triggering interactions. Leave system volume, user profiles, shared browsers and OS notification settings unchanged. If a path cannot be silenced, continue other safe work and flag the limitation. Record audio checks as untested unless verified without audible playback.

## Prioritize the requested outcome

- Read applicable workspace instructions, the latest checkpoint, defect list, existing PRs and current build. Record which fixes already exist, which are local, and which still need verification. Respect exclusions and authorization boundaries.
- Work first on unresolved safety, account isolation, order routing, risk enforcement and accounting defects. When fixes are requested, reproduce, capture before evidence, trace the cause, patch within scope, add regression coverage and repeat the original scenario. Preserve enforcement and account safeguards. Group changes by root cause. Publish only when authorized.
- Run isolated regressions alongside useful defect work where safe. Avoid spending the session watching repeated tests when actionable defects remain. If blocked, state what is missing and move to independent work. Do not duplicate fixes or silently substitute simulation for browser testing.

## Establish trustworthy fixtures

- Use dedicated users, isolated paper accounts and isolated services. Never trade live or write to shared data during paper QA. Confirm effective database branch, database name, pool size, direct versus pooled routing, timeouts, build and service readiness at runtime. A configuration file alone cannot prove what a running process used. Redact credentials, connection strings and sensitive identifiers from artifacts.
- Before and after each fixture, audit balances, positions, working orders and duplicates. Start flat with no working orders. Compare browser results with API responses, persisted orders, executions, positions and history. Recheck after refresh, reconnect, account switching and sign-in. Test separate users and edge cases, including overlapping limits, reductions, closes, reversals and exact thresholds.
- Stop affected submissions on uncertain or cross-account activity. Reconcile by account and submit token, checking again after the final wait. Distinguish confirmed refusals, delayed writes, missing evidence and database failures. A timeout or empty lookup alone never authorizes a retry. Verify final exposure and reconcile before resuming.
- For gateway failures, record the exact admission reason, reserved slots, pool readiness, idle connections and acquisition latency. Distinguish admission from connection acquisition. Test saturation separately from recovery. Compare one variable at a time. Trace important downstream records by ID and check for losses, duplicates and delayed delivery.

## Report and resume accurately

Keep a timestamped ledger and checkpoint with build, fixture, scenario, evidence, result, unresolved issues and next action. Follow the requested reporting schedule. For active testing targets, exclude downtime, setup and coding-only periods. Count overlapping intervals once and track pinned-build soak time separately. Verify process status and fresh results before reporting an ETA or completion. Separate repeated cases from unique scenarios and unexpected failures from expected protective rejections. Report passed, failed, blocked and untested items honestly. Close with verified changes, remaining defects, release status and final account audits.
