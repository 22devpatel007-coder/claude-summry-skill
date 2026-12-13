# summary - Chat Handoff Skill

Turns a long chat into one compact handoff note (goal, done, remaining, decisions, current state, next step) that you paste into a new chat. Saves tokens and keeps full context.

## What's inside
- `SKILL.md` - the skill itself (required)
- `README.md` - this guide

## Setup

### Option A: Claude.ai / Claude app
1. Open **Settings > Capabilities** (or **Customize > Skills**).
2. Make sure Skills / code execution is turned on.
3. Click **Upload skill** and choose `summary.zip`.
4. Toggle the `summary` skill on.

If upload asks for a folder structure, the zip already contains `summary/SKILL.md` at the right level.

### Option B: Claude Code
1. Unzip `summary.zip`.
2. Copy the `summary` folder to:
   - Personal (all projects): `~/.claude/skills/summary/`
   - Or one project only: `<project>/.claude/skills/summary/`
3. Restart Claude Code. Check with `/skills`.

## How to use
1. In a chat that has become long, type: `summary` (or "summarize this chat", "handoff").
2. Claude replies with one code block containing the handoff note.
3. Copy it.
4. Open a **new chat** and paste it as the first message.
5. Claude confirms the goal and continues from "Next action".

## Tips
- Run it before the chat gets too long, not after it starts forgetting.
- Check "Remaining" and "Current state" quickly; fix anything wrong before pasting.
- Large files and code are referenced by name, not pasted. Re-attach them in the new chat if needed.
- Want it in Hindi/Hinglish? Say: `summary in Hinglish`.

## Customize
Edit `SKILL.md`: change the template sections or the 300-800 word target to fit your workflow.
