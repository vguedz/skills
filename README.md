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

Claude Code prefixes plugin commands with the plugin name. For example, run `/vguedz-skills:recap` after installing the plugin. The examples below use the short names for skills installed directly. See the [Claude Code skill naming rules](https://code.claude.com/docs/en/skills#resolve-skills-that-share-a-name).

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

### explain-to-me

Explains a topic in plain words with a one-sentence answer, a few key points, and a small example for each important concept. Type `/explain-to-me how retries work` or pass a file path. Type `/explain-to-me` on its own to explain the last topic in the chat.

### recap

Gives a read-only recap of the conversation covering the goal, the catch, what got done, and what remains. Type `/recap` for the whole chat, `/recap password reset` to focus on one part, or ask for a plain-English catch-up.

### roast

Reviews code and decisions, ranking flaws by their impact and showing the evidence and cost of each one. Type `/roast feature/password-reset` to review a branch, or give it a file, document, or decision. Type `/roast` on its own to review the work in the current conversation.

### tldr

Summarizes a topic, file, or link in about 60 words, with a one-line answer and a few key points. Type `/tldr docs/design.md` to summarize a file, or `/tldr` on its own to summarize the chat.

**Requires `explain-to-me`** at `~/.claude/skills/explain-to-me/SKILL.md` for its wording and format.

### todo-list

Creates a Claude Code task list and keeps it updated until the work ends. Type `/todo-list Add password reset` to track a new goal or `/todo-list` on its own to track work already under way. You can also include the literal `/todo-list` in the middle of your request.

**Requires Claude Code's task tools.** Install this skill directly under `~/.claude/skills/todo-list/` to use the literal `/todo-list` command.

## Skill Structure

Each skill contains:

- `SKILL.md` — Instructions for the agent
- `EXAMPLES.md` — Concrete copy-pasteable patterns
- `references/` — Deep-dive supporting documentation
- `DISCLAIMER.md` — Attribution and legal disclaimer (if applicable)

## License

MIT
