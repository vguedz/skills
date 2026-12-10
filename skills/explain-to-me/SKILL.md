---
name: explain-to-me
description: "Explain a thing in plain words: a one-line TLDR, short key points, and a tiny example for each concept that matters."
disable-model-invocation: true
argument-hint: '[thing] — omit to explain the last topic in this chat'
---

# /explain-to-me

Explain `$ARGUMENTS` so a smart newcomer gets it in one quick read. With no argument, explain the last topic in this conversation.

If the thing lives in code or a file, read it first. Explain what you saw there.

## Words

- Use the short, common word. Write "use", not "utilize".
- Expand every acronym and technical name in plain words on first use.
- Write one idea per sentence, 12 words or fewer.

## Format

Use these three parts, in order, with the bold headers.

```
**TLDR**
<One sentence. The answer, nothing else.>

**Key points**
- <One idea, one short line.>
- <2–4 bullets total.>

**Example**
<Per important concept: one tiny, concrete case with real values or names from the work.>
```

A concept is *important* when the newcomer would be lost without it. Give each important concept its own example, labeled with the concept's name. Concepts that are obvious get no example.

## Done when

- The TLDR answers the question alone.
- Every important concept has an example.
- The whole answer fits on one screen.
