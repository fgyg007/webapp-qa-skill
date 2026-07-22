# Web App QA

A reusable Codex / Claude Code skill for testing real browser journeys with reproducible evidence.

## Modes

- **Report-only:** inspect, reproduce, capture evidence, and report without changing the application. This is the default.
- **Fix-and-retest:** diagnose authorized defects, implement narrow fixes, and rerun affected and adjacent journeys.

## What it checks

- critical user journeys and roles
- loading, empty, success, validation, permission, and failure states
- console and network failures
- refresh persistence, back/forward navigation, and deep links
- responsive behavior at representative desktop and mobile widths
- consistency across UI, API, and stored state when accessible
- evidence-backed pass, fail, and not-tested results

Browser-control tools perform clicks and screenshots; this skill defines what to test and what counts as accepted. Use a systematic debugging skill for non-obvious root causes.

## Install

```bash
git clone https://github.com/fgyg007/webapp-qa-skill.git ~/.codex/skills/webapp-qa
```

For Claude Code:

```bash
git clone https://github.com/fgyg007/webapp-qa-skill.git ~/.claude/skills/webapp-qa
```

## Use

```text
Use $webapp-qa in report-only mode to test the sign-up and first-run journey.
```

```text
Use $webapp-qa in fix-and-retest mode for this settings workflow. Do not touch production data.
```

## License

[MIT](LICENSE)
