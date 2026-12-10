# skills

Agent skills for AI coding assistants.

[![skills.sh](https://skills.sh/b/vguedz/skills)](https://skills.sh/vguedz/skills)

## Installation

### Via skills.sh

```
npx skills add vguedz/skills
```

### Via Claude Code

```
claude plugin install vguedz/skills
```

## Available Skills

### create-skill

Create, improve, and audit agent skills with concise progressive-disclosure structure, strong trigger descriptions, and a built-in quality review loop. Use when the user wants to create a new skill, enhance an existing skill-writing workflow, audit a skill, or package reusable agent instructions.

### react-testing

React Testing Library: user-centric component testing with queries, user-event simulation, async utilities, and accessibility-first API. Use when writing React component tests, selecting elements by role/label/text, simulating user events, or testing async UI behavior.

### full-build

End-to-end feature building: exhaustively map user paths, confirm scope, scaffold test blocks with UX comments, implement feature, write behavior-driven tests, gate on green tests + quality checks. Use when user wants to build a complete feature end-to-end, mentions "full build", or asks for use-case-driven feature development.

**Companion skills needed for full workflow:**

| Skill | Source | Why |
|-------|--------|-----|
| `react-testing` | This repo (`skills/react-testing/`) | React Testing Library patterns for React apps |

### map-use-cases

Maps what people can and cannot do with an app, feature, API, CLI, or library by reading its code, then writes a concise guide for review and confirmation. Use when understanding a product's behavior, documenting it before tests, or creating an evidence-backed use-case map.

### learning-session

Turn an explanation into understanding through a Teacher–Intern teach-back loop. The Teacher builds a sourced mental model, the learner manually triggers an entry-level Intern, and the Intern grills the learner until a beginner-friendly artifact can be written from what survived.

**Companion skills required:**

| Skill | Source | Why |
|-------|--------|-----|
| `teach` | [Matt Pocock's skills](https://github.com/mattpocock/skills) | Teacher role, trusted resources, and the stateful learning workspace |
| `grill-me` | [Matt Pocock's skills](https://github.com/mattpocock/skills) | One-question-at-a-time Intern pressure testing |

### enhance-skill

Audit, grade, and patch a drafted skill against the five failure modes: premature completion, duplication, sediment, sprawl, and no-op. Use when the user says "audit this skill", "grade this draft", "patch this skill", or after a skill has just been drafted.

**Requires `writing-great-skills` from [Matt Pocock's skills](https://github.com/mattpocock/skills)** — provides the vocabulary, principles, and content-type model that enhance-skill enforces.

### smoke-tests

Executes focused feature smoke tests, maps every acceptance criterion to concrete test evidence, produces a robust suite report, and saves the result locally or posts to the issue tracker when appropriate. Use when a feature needs acceptance verification, a smoke test pass, release confidence, issue validation, or a criterion-by-criterion test report.

### vg-design

Production-grade frontend design engineering with Emil Kowalski's animation philosophy, anti-slop UI patterns, premium visual design, and full-output enforcement. Aggregates and optimizes standards from emil-design-eng, vercel-composition-patterns, impeccable, design-taste-frontend, high-end-visual-design, and full-output-enforcement. Use when designing, building, or reviewing frontend interfaces — landing pages, portfolios, dashboards, product UI, forms, animations, design systems.

## Skill Structure

Each skill contains:

- `SKILL.md` — Instructions for the agent
- `EXAMPLES.md` — Concrete copy-pasteable patterns
- `references/` — Deep-dive supporting documentation
- `DISCLAIMER.md` — Attribution and legal disclaimer (if applicable)

## License

MIT
