---
name: tldr
description: "Summarize a topic, file, link, or this chat in plain words: a one-line TLDR plus a few short key points."
disable-model-invocation: true
argument-hint: '[topic | file | URL] — omit to summarize this chat'
---

# /tldr

Summarize `$ARGUMENTS` for a newcomer who has a minute. With no argument, summarize this conversation.

Read `~/.claude/skills/explain-to-me/SKILL.md` first. Its **Words** and **Format** are the tone and shape for this summary. Read the thing itself before you write: a file, a link, or the chat.

## Cut

Keep the **TLDR** and **Key points** parts. Drop **Example** unless one concept leaves the newcomer lost without it. Then add that one example only.

## Done when

- The TLDR answers "what is this?" alone.
- Key points cover only what changes the reader's next move.
- The summary fits in about 60 words.
