# Antigravity Software Factory

A trust-first, multi-model **Software Factory** customization bundle for **Google Antigravity**—combining structured human-in-the-loop gates, isolated worktree implementation, adversarial zero-self-approval code review, real-product `/browser` verification, and check-first `/learn` hardening.

- **v1.0.0 Release**: [v1.0.0](https://github.com/ooshvedoo/antigravity-software-factory/releases/tag/v1.0.0)
- **Live Example Repo**: [pulsegrid-saas-pricing-calculator](https://github.com/ooshvedoo/pulsegrid-saas-pricing-calculator)
- **Live Example Demo**: [PulseGrid on GitHub Pages](https://ooshvedoo.github.io/pulsegrid-saas-pricing-calculator/)
- **GitHub Project Hub**: [Antigravity Software Factory — Tool & Live Demo](https://github.com/users/ooshvedoo/projects/1)

---

## Core Philosophy (Trust First, Automation Second)

```text
1. Business Discovery (Human Gate 1)
   └─▶ 2. Technical Plan & Proof of Done (Human Gate 2)
          └─▶ 3. Autonomous Multi-Agent Build (Isolated Worktrees + Checks)
                 └─▶ 4. Independent Adversarial PR Review (factory-reviewer)
                        └─▶ 5. Real-Product /browser QA (Desktop + Mobile)
                               └─▶ 6. /learn Check-First Hardening & Gated Release
```

- **Human-in-the-Loop at High-Leverage Gates Only**: Humans collaborate on **Discovery** and **Planning** and approve **Release**; inner-loop engineering runs autonomously.
- **Checks Over Prose Rules**: Every recurring bug or review finding becomes an automated test, linter, or contract check first—prose rules are reserved for judgment calls.
- **Strict Author/Reviewer Separation**: `factory-reviewer` inspects raw diffs and test rigor in a fresh context and never trusts author summaries.
- **Verify the Real Product**: User-facing changes are verified live via `/browser` across desktop (`1440×900`) and mobile (`390×844`) viewports with screenshot artifacts.
- **Least-Privilege Automation**: Scheduled `/automation` jobs start paused and record minimal scoped permissions.

---

## Bundle Contents

| Path | Purpose |
| :--- | :--- |
| [`skills/software-factory/SKILL.md`](skills/software-factory/SKILL.md) | 6-phase Software Factory orchestration skill |
| [`skills/software-factory/references/`](skills/software-factory/references/) | Discovery, Plan, and PR Review templates |
| [`agents/factory-discoverer.md`](agents/factory-discoverer.md) | Interactive Business Analyst (`pro` tier, read-only) |
| [`agents/factory-planner.md`](agents/factory-planner.md) | System Architect (`pro` tier, read-only) |
| [`agents/factory-builder.md`](agents/factory-builder.md) | Autonomous Implementer (`branch` worktree) |
| [`agents/factory-reviewer.md`](agents/factory-reviewer.md) | Adversarial PR/Code Reviewer (`pro` tier, read-only) |
| [`agents/factory-verifier.md`](agents/factory-verifier.md) | Real-Product `/browser` QA Verifier |
| [`rules/software-factory-invariants.md`](rules/software-factory-invariants.md) | Six non-negotiable factory invariants |
| [`prompts/antigravity-software-factory-prompt.md`](prompts/antigravity-software-factory-prompt.md) | Original bootstrap prompt used to generate this setup |

---

## Installation

### Option A: Global Install (`~/.gemini/config/`)
Makes `/software-factory`, the `factory-*` subagents, and the invariants available across all workspaces:

```bash
git clone https://github.com/ooshvedoo/antigravity-software-factory.git
cd antigravity-software-factory

mkdir -p ~/.gemini/config/{skills,agents,rules}
cp -R skills/software-factory ~/.gemini/config/skills/
cp agents/factory-*.md ~/.gemini/config/agents/
cp rules/software-factory-invariants.md ~/.gemini/config/rules/
```

### Option B: Workspace Install (`.agents/`)
Scopes the factory to a single repository:

```bash
mkdir -p .agents/{skills,agents,rules}
cp -R path/to/antigravity-software-factory/skills/software-factory .agents/skills/
cp path/to/antigravity-software-factory/agents/factory-*.md .agents/agents/
cp path/to/antigravity-software-factory/rules/software-factory-invariants.md .agents/rules/
```

---

## Usage

Invoke the skill in Antigravity with a raw product idea:

```text
/software-factory Build a lightweight, local-first SaaS Pricing & Seat Calculator web app...
```

See [pulsegrid-saas-pricing-calculator](https://github.com/ooshvedoo/pulsegrid-saas-pricing-calculator) and its `FIELD_NOTES.md` for a complete 12-minute end-to-end build walkthrough.

## License

[MIT](LICENSE)
