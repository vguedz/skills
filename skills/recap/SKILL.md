---
name: recap
description: "Recap the current work in plain, non-technical language, using the fixed goal / catch / wins / to-do format. Use when the user types /recap, or asks for a plain-English recap, summary, or catch-up. Recaps this conversation. Read-only."
user-invocable: true
argument-hint: '[focus] — omit to recap the whole chat; add a focus to narrow it'
allowed-tools:
  - Read
---

# /recap — plain-English recap

Recap the work back so a newcomer understands the whole feature. The output is a fixed four-part shape: the goal, the catch, the wins, the to-do list. Read-only — this skill never writes anything.

## The newcomer test

Write every line for **the newcomer**: a smart colleague who has never seen this work and does not know its jargon. The test governs every word of the report:

- Use everyday words. Prefer "reward the holders" over "accrue points to the position set".
- Write short sentences. One idea each.
- Expand every acronym and technical name in plain words the first time it appears (YT → "the earns-interest piece").
- Anchor the core idea with one analogy the newcomer already knows ("Think of it as Pendle, but on Solana").

## What to recap

Recap **this conversation** — the current context we share. Cover the goal we set, what we built or decided, and what is still open. This is always the source.

The user may name a focus (a feature, a decision, a file we touched). Then recap that part of the conversation instead of the whole chat. Keep the same format.

Draw every claim from the conversation itself — what we said, built, decided, or ran. Do not read outside sources unless the user points at one. When the user points at a file, read it, then apply the same format.

State the source in one line before the report (for example: "Source: this conversation.").

## The output format

Reproduce these four parts, in order. Keep the bold headers; adapt only the words in parentheses to the work. Every claim traces to something real in the conversation — what we said, a change we made, a result we saw. Report finished work as finished and open work as open; invent no progress.

```
**What we're building (the goal)**

<2–4 plain sentences: what this is and why it matters, with one analogy.>
<If the thing splits into parts, add a short list — one part per line, each with a plain tag:>
- <part> (<plain description>) → <reward it / skip it / the outcome>

**Why it's hard (the catch)**

<The main obstacle, in plain words. What makes this harder than it looks.>

**What we've done (wins so far)**

1. <One finished thing, one plain sentence, with a real result — a number, a proof, a locked decision.>
2. <…>

**What's still left** — quick to-do list

- [ ] <One plain next action.>
- [ ] <…>
```

Drop **the catch** only when the work has no real difficulty to name. Keep the other three parts always.
