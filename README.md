# Business Skills Steroid

![Business Skills Steroid](assets/hero.svg)

**Decide with numbers, not vibes: ten skills for pricing, runway, sales, hiring and investor updates.**

Ten original, ready-to-install skills. Each one is a focused procedure with inputs, steps, an output format and guardrails — not a vague persona prompt. Works in Claude Code as `/skill-name`, and each `skills/<name>/` folder can be uploaded to Claude.ai where custom skills are supported.

## Try it in 30 seconds

```bash
git clone https://github.com/M1000coder/business-skills-steroid.git
cd business-skills-steroid
./install.sh          # copies the 10 skills to ~/.claude/skills
```

Then in Claude Code type e.g. `/runway-burn-planner` — or just describe the task and let the skill description trigger it.

Project-only install instead: copy `skills/*` into your project's `.claude/skills/`.

## The 10 skills

| Command | Skill | What it does |
|---|---|---|
| `/runway-burn-planner` | Runway & Burn Planner | Model cash runway under base, cut, and growth scenarios. Use when a founder needs to know how many months remain and which lever extends survival most. |
| `/pmf-signal-auditor` | Product-Market Fit Signal Auditor | Score real PMF signals from retention, pull, and willingness to pay. Use when traction feels promising but churn or weak repeat use suggests false fit. |
| `/pricing-experiment-designer` | Pricing Experiment Designer | Design a clean price test with tiers, guardrails, and success metrics. Use before raising prices, adding a tier, or moving from free to paid. |
| `/cac-payback-modeler` | CAC Payback Modeler | Compute fully-loaded CAC, LTV, and payback by channel. Use when ad spend is scaling and it is unclear which channel actually makes money. |
| `/churn-root-cause` | Churn Root-Cause Analyzer | Cluster churn reasons into fixable causes with revenue at risk. Use when churn rises and exit surveys give vague answers like too expensive. |
| `/founder-fit-checker` | Founder-Market Fit Checker | Assess unfair advantage, obsession, and gaps before committing years. Use when choosing between startup ideas or evaluating a co-founder pairing. |
| `/captable-scenario-builder` | Cap Table Scenario Builder | Model dilution across rounds, option pools, and SAFEs. Use before signing a term sheet or promising equity to early hires. |
| `/investor-update-drafter` | Investor Update Drafter | Write a crisp monthly investor update from raw metrics and notes. Use when updates slip, get bloated, or hide bad news investors will find anyway. |
| `/sales-pipeline-qualifier` | Sales Pipeline Qualifier | Qualify deals with evidence-based scoring and next-step discipline. Use when pipeline looks full but closes keep slipping quarter to quarter. |
| `/hiring-plan-sequencer` | Hiring Plan Sequencer | Sequence hires by bottleneck, budget, and onboarding capacity. Use when every team wants headcount and runway cannot fund all of it. |

## Also inside

- `.claude/agents/business-specialist.md` — a subagent that routes work to these 10 skills.
- `.claude/commands/business.md` — a `/business` command that picks the right skill for your task.
- `.claude-plugin/plugin.json` — plugin manifest for Claude Code plugin installs.
- `index.html` — offline catalog page listing every skill with copy-ready install commands.
- `tests/test.js` — validation suite (frontmatter rules, uniqueness, structure). Run `node tests/test.js`.

## Honest limits

Skills are instructions, not new model abilities or tools. They cannot browse, run code or access accounts unless your Claude setup already can. Quality still depends on the inputs you give; each skill says what it needs and refuses to invent the rest.

Free to use, modify and share. No account, no tracking, no uploads.
