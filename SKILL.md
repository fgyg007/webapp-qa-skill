---
name: webapp-qa
description: Test web applications through real browser journeys with reproducible evidence, console and network inspection, responsive checks, persistence checks, and explicit acceptance results. Use when the user asks to QA, smoke-test, dogfood, visually inspect, regression-test, or verify a web page or workflow. Support report-only and fix-and-retest modes; default to report-only unless repair is explicitly requested.
---

# Web App QA

Test what users experience, preserve evidence, and distinguish observed failures from inferred causes.

## Choose the Mode

- **Report-only:** inspect and report without changing application code, data, configuration, or services. Use by default.
- **Fix-and-retest:** reproduce, diagnose, implement authorized fixes, and rerun affected journeys.

State the selected mode and test scope before acting. Respect explicit exclusions such as “frontend only” or “do not touch production data.”

## Establish the Test Contract

1. Identify the application URL, environment, build or commit, user role, and allowed test data.
2. Derive critical journeys and acceptance criteria from the request, product docs, existing tests, and code routes.
3. Separate machine-verifiable behavior from subjective human acceptance.
4. Prefer a dedicated test account and reversible test records. Never expose credentials in output.
5. Do not test destructive production actions without explicit authorization and a recovery plan.

## Prepare the Application

- Inspect project instructions and existing test tooling before starting or installing anything.
- Verify the application is reachable and identify frontend and API origins.
- Use the available in-app browser for isolated local testing; use Chrome when the task depends on the user’s existing signed-in state or extensions.
- Capture the initial viewport, console state, and relevant failed network requests.

## Run Each Journey

For every critical path:

1. Begin from a defined state.
2. Perform the actions a real user would take.
3. Check navigation, controls, keyboard behavior, labels, feedback, and error recovery.
4. Check loading, empty, success, validation, permission, offline, and server-error states when relevant.
5. Refresh or reopen the page to verify persistence.
6. Check back/forward navigation and direct/deep links when relevant.
7. Inspect console errors and failed or malformed network requests.
8. Verify data consistency across UI, API, and persistence boundaries when accessible.
9. Repeat essential paths at representative desktop and mobile widths.
10. Capture concise screenshots or logs that prove failures and important passes.

Do not treat visual inspection as proof of backend persistence, or a successful HTTP response as proof of usable UI behavior.

## Classify Findings

Record each finding with:

- severity: blocker, high, medium, or low;
- environment and user role;
- exact reproduction steps;
- expected and actual behavior;
- evidence;
- affected scope;
- suspected cause clearly labeled as an inference.

Avoid duplicate findings for one root symptom. Separate a product decision, enhancement, and defect.

## Fix and Retest

In fix-and-retest mode:

1. Reproduce the finding before editing.
2. Use `systematic-debugging` for non-obvious failures and let it own the root-cause conclusion.
3. Implement the narrowest authorized change.
4. Rerun the exact failing journey.
5. Run adjacent regression journeys and automated checks.
6. Update the finding with before/after evidence and final status.

Do not silently switch from report-only to repair mode.

## Deliver the QA Result

Report:

1. tested environment, build, roles, devices, and scope;
2. journeys attempted and pass/fail/not-tested status;
3. findings ordered by severity with evidence;
4. fixes and retest results, if authorized;
5. console, network, responsive, and persistence observations;
6. untested areas and why they remain untested;
7. subjective checks that still require a human.

