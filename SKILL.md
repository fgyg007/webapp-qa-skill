---
name: webapp-qa
description: "Verify web UI behavior through browser journeys for requested QA, smoke tests, visual checks, or regression testing."
---

# Web App QA

Test the requested experience in its actual environment. Infer report-only or fix-and-retest from existing authorization; a repair/build task includes verification and fixing regressions caused by the change. A stand-alone audit does not authorize code repair.

Identify the URL, relevant user role, environment, and acceptance criteria from available context. Use reversible local fixtures or authorized test records; do not mutate production data merely to demonstrate a control. Read-only browsing is sufficient when the requested check permits it.

Run the affected user journey and inspect its visible outcome. Select other checks by the changed behavior:

- persistence changes: refresh/reopen and inspect the relevant API/storage result;
- layout or responsive changes: representative affected viewports;
- navigation changes: back/forward and direct links;
- input or interaction changes: relevant validation, keyboard behavior, and feedback;
- integration failures: relevant console and network evidence.

A narrow visual change does not require every error state, viewport, and persistence check. For comprehensive QA, cover the requested critical journeys and state the scope. Use the browser selected by the user; otherwise choose the available browser appropriate to local isolation or existing signed-in state.

Record actionable failures with reproduction, expected/actual behavior, evidence, and impact. Distinguish observations from hypotheses and avoid duplicate findings for one symptom. For a non-obvious defect, use `systematic-debugging` when helpful.

In repair mode, fix within scope and rerun the failed journey plus justified adjacent checks. Finish once acceptance criteria and required checks pass. Report passes, failures, fixes, and material untested areas; do not impose a fixed report template on a one-step check.
