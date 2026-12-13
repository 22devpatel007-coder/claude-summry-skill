---
name: summary
description: Summarize the current chat into a compact handoff note (goal, done, remaining, decisions, state, next step) to paste into a new chat. Use when asked to summarize, hand off, or continue elsewhere.
---

# Summary (Chat Handoff)

Produce ONE handoff note that lets a fresh chat continue the work with zero re-explaining. Full context, minimum tokens.

## When to use
User says: summary, summarize this chat, handoff, continue in new chat, save context, context is getting long, resume later.

## Process
1. Scan the whole chat once. Do not ask questions unless something critical is missing.
2. Keep only what is still true and still needed. Drop superseded ideas, dead ends (except the one-line "tried and failed" list), greetings, and explanations the user already understood.
3. Write the note using the template below. Output it inside a single code block so it copies cleanly.
4. After the block, add one line: "Paste this as the first message in a new chat." Nothing else.

## Template

```
# HANDOFF: <project / task name>

## 1. Goal
<1-3 lines: what we are building/solving and why; what finished looks like>

## 2. Background / Context
- Who/what it is for (audience, platform, tech stack, language, tone)
- Key facts the next chat must know

## 3. Decisions made (with reason)
- <decision> - <why, 3-8 words>

## 4. Done (completed)
- [x] <item> - <file/link/where it lives>

## 5. Remaining (in priority order)
- [ ] 1. <next task, specific>
- [ ] 2. ...

## 6. Current state
<exactly where we stopped: which step, which file, what was last output, any partial work>

## 7. Important assets (verbatim)
- Names, paths, URLs, IDs, commands, config values, final code/text snippets that must not be paraphrased

## 8. Constraints & preferences
- Rules the user set: format, length, style, language, tools to use/avoid, budget/token limits

## 9. Tried & failed / Open issues
- <what did not work> -> <why>
- Open question/blocker: ...

## 10. Next action
<the single first thing the new chat should do>
```

## Token-saving rules
- Dense fragments, not sentences. No filler, no "we discussed", no narration.
- Target 300-800 words total. Longer only if the project truly needs it.
- Never paste full code or long text. Reference the file name/path. Include only short critical snippets (under ~15 lines) or exact values that must stay verbatim.
- Keep final versions only; delete earlier drafts and rejected options.
- Merge duplicates; one fact once.
- Keep exact identifiers verbatim (names, paths, commands, numbers, dates). Paraphrase everything else.
- Skip any section that is empty instead of writing "N/A".
- Use the user's own terms and language.

## Quality check before sending
- Could a new chat start work right now using only this note?
- Is every Remaining item specific and actionable?
- Is Current state precise enough to avoid redoing finished work?
- Did I remove everything that is no longer needed?

## Optional: resume prompt
End the code block with:
"Read the handoff above. Confirm the goal in one line, then start with Next action. Do not redo anything under Done."
