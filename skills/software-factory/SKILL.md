---
name: software-factory
description: Orchestrates an end-to-end, trust-first Software Factory workflow that takes a raw product idea from interactive Business Discovery through structured planning, autonomous multi-model implementation, independent adversarial PR/code review, real-product browser verification, continuous check-first learning, and gated deployment with minimal human intervention. Use when starting a new project, building a feature end-to-end, or deploying an idea autonomously with human-in-the-loop discovery and planning gates.
---

# Software Factory Skill

## Core Philosophy (Trust First, Automation Second)

A software factory is not a single coding agent running unattended—it is the **system around the agents**: clear specifications, isolated sandboxes, multi-model specialization, executable verification checks, independent review gates, real-product inspection, and least-privilege automation.

This skill maximizes autonomy while avoiding "dark factory" failure modes (unreviewed slop, silent test weakening, and unverified deployments) by enforcing five non-negotiable principles:

1. **Human-in-the-Loop at High-Leverage Gates Only**: The human actively collaborates during **Phase 1 (Business Discovery)**, approves **Phase 2 (Technical Plan & Proof of Done)**, and controls **Phase 6 (Release & Automation Permissions)**. All inner-loop engineering (Phases 3–5) runs autonomously without micromanagement.
2. **Every Correction Becomes an Executable Check**: Never rely solely on adding prose lines to `AGENTS.md` or `GEMINI.md` when a bug or mistake occurs—written rules can be ignored. Convert every recurring or structural correction into an automated test, linter rule, schema check, or CI gate that fails automatically. Use written rules only for judgment calls that cannot be codified in code (such as keeping PRs minimal).
3. **Strict Author/Reviewer Separation (Multi-Model Adversarial Review)**: The agent that writes code or tests **never** approves its own work. A fresh, independent reviewer subagent inspects raw diffs and test coverage directly, explicitly ignoring the author's self-reported summary.
4. **Verify the Real Product, Not Just Unit Tests**: Green unit tests prove only that tests passed—not that the product works or renders correctly. Every user-facing change must be verified live via `/browser` across desktop and mobile viewports with saved screenshot artifacts.
5. **Progressive Autonomy with Scoped Permissions**: Never automate an unverified pipeline. Every recurring task created with `/automation` starts paused, runs once under supervision to record minimal scoped sandbox permissions (`read_file`, `write_file`, `command`, `mcp`), and scales autonomy only after proving reliable.

---

## Multi-Model Reasoning Topology

Delegate phases to specialized subagents with explicit model tiers to balance deep reasoning, cost, and speed:

| Role | Custom Subagent | Model Tier | Workspace Mode | Responsibility |
| :--- | :--- | :--- | :--- | :--- |
| Business Analyst | `factory-discoverer` | `pro` | `inherit` (read-only) | Interactive business discovery, KPI definition, scope & non-goals |
| System Architect | `factory-planner` | `pro` | `inherit` (read-only) | Codebase exploration, minimal-scope plan, Proof-of-Done matrix |
| Implementer | `factory-builder` | `inherit` / `pro` | `branch` (isolated Git worktree) | Writes production code and executable checks inside sandbox |
| Adversarial Reviewer | `factory-reviewer` | `pro` | `inherit` (read-only) | Independent PR/code/test audit; never trusts author summaries |
| Fast Parallel Auditor | built-in `research` / workflow worker | `flash` | `inherit` (read-only) | High-volume cross-file consistency scans, lint/static triage |
| Real-Product QA | `factory-verifier` | `pro` / `flash` | `inherit` | Drives live app via `/browser` (desktop + mobile) and captures evidence |

When any implementation or debugging loop fails twice on a complex defect (race conditions, subtle state bugs, algorithmic flaws), escalate automatically using `/boost` before retrying.

---

## End-to-End Execution Pipeline

Execute the following six phases in strict order. Do not skip phases or begin coding before Gate 1 and Gate 2 are explicitly approved by the human.

### Phase 1: Interactive Business Discovery (Human-in-the-Loop Gate 1)

**Goal**: Transform a raw idea into a validated, unambiguous Business & Product Specification before any architecture or code is designed.

1. Invoke `factory-discoverer` (using Antigravity's `/grill-me` interview style).
2. Interview the human **one question at a time**, providing a concise **recommended default answer** for every question so the human can confirm quickly or steer decisively.
3. Cover all six discovery pillars:
   - **Problem & Target User**: Who has the problem, how they solve it today, and why that fails.
   - **Business Value & Success Metrics**: Primary KPIs, monetization or ROI logic, and what makes this worth shipping.
   - **MVP Scope & Explicit Non-Goals**: Exact v1 features *and* explicit exclusions so agents never over-build or silently cut critical paths.
   - **Core User Journeys & Edge Cases**: Happy paths, failure states, empty states, and security/abuse boundaries.
   - **Technical & Operational Constraints**: Preferred stack, budget, hosting/deployment target, external APIs/MCP servers, compliance/privacy limits.
   - **Proof of Done**: Concrete observable criteria—both automated checks and real-product behaviors—that prove the idea is ready to ship.
4. Synthesize answers into an artifact at `docs/specs/<slug>-discovery.md` using `references/discovery-template.md`.
5. **GATE 1 (Mandatory Human Review)**: Present `docs/specs/<slug>-discovery.md` as a reviewable artifact. Allow the human to leave inline comments, challenge assumptions, or refine scope. Do **not** proceed to Phase 2 until the human explicitly approves (`Proceed`).

### Phase 2: Architecture & Minimal-Scope Technical Planning (Human-in-the-Loop Gate 2)

**Goal**: Produce a tight, reviewable engineering plan that specifies exact files, contracts, and verification tests before modifying any code.

1. Run `/plan` via `factory-planner` grounded strictly in `docs/specs/<slug>-discovery.md` and the current repository.
2. Produce `docs/plans/<slug>-plan.md` using `references/plan-template.md`, containing:
   - **Architecture & Data Flow**: Components, interfaces, and dependencies.
   - **Atomic Work Queue**: Small, independently testable tasks/PRs (each small enough to review quickly and revert cleanly).
   - **Explicit Inclusions & Exclusions**: What will be changed and what must **not** be touched (preventing unrequested refactors).
   - **Executable Check Matrix**: Exact unit, integration, contract, and cross-file consistency tests to write *alongside* each task.
   - **Real-Product Verification Script**: Exact user flows and viewports (desktop + mobile) to verify via `/browser`.
3. **GATE 2 (Mandatory Human Approval)**: Present the plan artifact for inline comments. If the human asks to shrink scope, preserve test rigor—never silently weaken verification checks to make a diff smaller. Wait for explicit `Proceed` before entering Phase 3.

### Phase 3: Autonomous Multi-Agent Implementation (Inner Loop)

**Goal**: Execute the approved plan with minimal human interaction inside isolated sandboxes.

1. Orchestrate execution with `/run-workflow`:
   - Spawn `factory-builder` agents in isolated Git worktrees (`workspace: branch`) for independent tasks so parallel edits never collide.
   - Use `flash`-tier parallel workers for read-only cross-file consistency scans (e.g., verifying registries, schemas, docs, and config files stay synchronized).
2. **Check-First Implementation Rule**:
   - Every task must ship with its planned executable checks (tests, schema validators, linters).
   - Whenever a bug is encountered during implementation, write a failing test that reproduces the exact bug pattern *first*, then fix the code so the check turns green and prevents recurrence permanently.
3. Run the full local test suite, typechecker, and linter inside the sandbox. Do not hand off to review until all local checks pass.
4. Open a structured Pull Request (via Git/GitHub CLI or MCP) linking back to `docs/specs/<slug>-discovery.md` and `docs/plans/<slug>-plan.md`.

### Phase 4: Independent Multi-Model PR & Code Review (Zero Self-Approval)

**Goal**: Objectively verify that the code and its tests genuinely satisfy the specification—not merely that a weak test turned green.

1. Spawn a fresh `factory-reviewer` (`pro` model) with **no shared author context**.
2. Instruct `factory-reviewer` explicitly:
   - **Do not trust the author's summary or claim of completion.**
   - Inspect the raw `git diff`, surrounding affected files, and full test files against `references/pr-review-checklist.md`.
   - **Anti-Weak-Test Audit**: Verify tests cover *all* affected patterns, files, and edge cases—not just a single happy-path sample. Flag any test that was narrowed or mocked away.
   - **Scope Discipline Check**: Flag unrequested rewrites, dead code, missing error handling, security vulnerabilities, or cross-file desynchronization.
3. **Autonomous Fix-and-Reverify Cycle**:
   - If `factory-reviewer` returns `CHANGES_REQUESTED`, route the exact line-level findings back to `factory-builder` to fix both code and tests, then re-invoke the same persistent `factory-reviewer` to confirm every finding is resolved.
   - Cap autonomous review/fix iterations at **3 cycles**. If unresolved after 3 cycles (or if a hard bug persists), escalate once with `/boost`; if still unresolved, pause and escalate cleanly to the human with a concise blocker summary.

### Phase 5: Real-Product Verification (`/browser` & Live Artifacts)

**Goal**: Confirm the actual running application works for a real user—beyond what unit tests can see.

1. Launch the built application in a local or staging preview environment.
2. Invoke `factory-verifier` using `/browser` to exercise every user journey defined in the Proof-of-Done matrix:
   - Test both **desktop** (e.g., `1440x900`) and **mobile** (e.g., `390x844`) widths.
   - Click through real interactive flows, verify rendered data, check browser console/network errors, and confirm zero layout breakage.
   - Save desktop and mobile **screenshots as reviewable artifacts** attached to the run/PR.
3. If visual, layout, or runtime issues appear, route the screenshots and DOM/console findings back to `factory-builder` -> `factory-reviewer` -> `factory-verifier` until clean.

### Phase 6: Continuous Learning, Gated Release & Progressive Automation

**Goal**: Ship safely, permanently harden the factory from every lesson learned, and automate only proven, permission-scoped workflows.

1. **Continuous Learning (`/learn`)**:
   - After each completed job or human correction, run `/learn` to digest the session.
   - **Enforce Check-Over-Rule Priority**: Propose executable tests/linters/CI checks first for every factual or structural defect; propose concise written rules in `.agents/rules/` only when human judgment is required.
   - Present proposed checks and rules for one-click human approval (`Proceed`).
2. **Release Gate (Human Accountability)**:
   - Present a single concise **Release Readiness Packet**:
     - Link to PR + green CI/test status
     - `factory-reviewer` sign-off verdict
     - `/browser` desktop & mobile screenshot artifacts
     - Concise diff summary & rollback command
   - By default, **merging to `main` and deploying to production remain gated on explicit human confirmation** (one click / approval).
3. **Progressive Automation (`/automation`)**:
   - When the human asks to automate a recurring check, monitoring job, or deployment step, create it via `/automation`.
   - Every new automation **starts paused**.
   - Always run a **supervised test pass** first so Antigravity records the exact minimal `agent_permissions` needed inside the sandbox (e.g., specific `command(...)`, `read_file(...)`, `mcp(...)` grants—never wildcards).
   - Start with read-only scheduled jobs (e.g., daily consistency checks, PR health digests, staging smoke tests) and expand write/deploy autonomy incrementally only as trust is demonstrated.

---

## Escalation & Safety Rules

Pause autonomous execution and notify the human immediately if:
- Business requirements are ambiguous or conflict with `docs/specs/<slug>-discovery.md`.
- An action is destructive, irreversible, touches production data/secrets, or requires expanding sandbox permissions.
- The autonomous review/fix loop exceeds 3 cycles without converging.
- External credentials, billing/paid API provisioning, or third-party approvals are needed.
