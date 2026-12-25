---
trigger: always_on
description: Core non-negotiable engineering invariants for the Software Factory workflow.
---

# Software Factory Invariants

1. **No Code Before Discovery & Plan Approval**: Never modify application source files for a new idea or feature until `docs/specs/<slug>-discovery.md` and `docs/plans/<slug>-plan.md` are approved by the human.
2. **Checks Over Prose Rules**: Whenever a bug or correction occurs, implement an executable check (test, linter, schema check, CI assertion) first. Add a written rule only when the requirement relies on human judgment that cannot be tested programmatically.
3. **No Self-Approval**: The agent that writes code or tests must never approve its own PR. Always route through `factory-reviewer` in a fresh context.
4. **No Silent Test Weakening**: Reducing change scope must never silently reduce test coverage or pattern completeness.
5. **Real-Product Verification**: User-facing changes are not done until verified live via `/browser` on desktop and mobile with screenshot artifacts.
6. **Least-Privilege Automation**: Never create active unattended `/automation` jobs with wildcard permissions. Every automation starts paused and runs once supervised to record minimal scoped grants.
