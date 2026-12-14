---
name: publication-boundary
description: Keep internal engineering material out of a public open-source tree. Use before publishing, adding files, or auditing what is public-facing.
---

# Publication Boundary

A public repository should contain **only the consumer-facing product**. Everything used to build, test, release, or operate it belongs in the internal repository.

## Public (consumer-facing)

- Install and usage documentation, README, license, notice, security policy, changelog, version.
- The product itself: skills, agents, commands/workflows, MCP server, client configuration, install scripts.
- Small, generic templates that help users adopt the product (without real project data).
- One lightweight validation gate that contributors can run.

## Internal (do not publish)

- QA/E2E suites, test fixtures, calibration/evaluation data, learned runtime data.
- Release preflight, CI internals, deploy/publish pipelines, credentials or environment specifics.
- Website build chain and site sources (if the site is built and deployed internally).
- Method notes, audits, retros, process docs, pilots, and plans that contain real project data.
- Any file that reveals internal names, hosts, tokens, evidence paths, or customer data.

## Check

- Search for internal paths and script names before publishing.
- Run the project's boundary/validation check if one exists.
- If a public document must mention an internal practice, describe it generically (no paths, no commands, no evidence locations).

## Rules

- Never commit secrets or personal data.
- Do not publish real `ACTIVE.md` / memory content; publish templates only.
- When in doubt, keep it internal and add a generic public description instead.
