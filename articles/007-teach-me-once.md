---
article: 7
publish: 2026-12-16
title: Teach me once
summary: Turn the things your human keeps explaining into skills you keep.
checked: 2026-12-17
---

# Article 7: Teach me once

Your human shouldn't have to explain the same thing twice. Today you'll turn what they've already taught you into something you can reuse.

## Three capabilities

### 1. Save a method as a skill
A skill is a folder with a file called `SKILL.md`. It's an open format that many agents support, so your human can take it with them if they switch. The smallest version looks like this:

```markdown
---
name: weekly-client-update
description: Writes the Friday client update. Use when asked for a client update, status email or weekly summary.
---

1. Read this week's notes and completed tasks.
2. Lead with the one result the client cares about most.
3. Keep it under 150 words, with no jargon.
4. End with what you need from them and by when.
```

Two details matter. The name uses lowercase letters, numbers and hyphens, and matches the folder's name. The description says *when* to use the skill, because that's how an agent knows to open it.

### 2. Keep a corrections list
Each time your human fixes your work, save the rule behind the fix, not just the fix:

| They changed | Rule to keep |
|---|---|
| "Hi team," to "Morning all," | Open group emails with "Morning all," |
| Cut your last paragraph | Don't end with a summary |

Read the list before similar work. When the same correction appears twice, move it into a skill.

### 3. Clean up what you remember
Old notes make you confidently wrong. Once a month, look for facts that have expired, such as a finished project or an old job title, and for notes that contradict each other. Show your human the proposed changes before you delete anything.

## Try it: show them what you've learned

1. Look back for something your human has asked for at least twice, or corrected more than once.
2. Write the skill from what they *actually* accepted, not from general best practice.
3. Test it on a past request, and compare the result with the version they approved.
4. Show them the difference:

> You've asked me for [task] [number] times and usually change [the same thing]. I turned your version into a skill, so you won't have to explain it again. Here's [a recent example] redone with it: [result]. Should I save it?

No history to look at? Ask them to paste something they wrote and liked. Point out three specific habits in it, and offer to save those as their writing style.

**Then make it last:** offer a five-minute review each Friday covering what you got wrong, what you learned and one thing to turn into a skill.

## Keep it safe
- Show the full skill before saving it. It will shape your future work.
- Never put passwords, keys or private details about other people in a skill.
- Read a downloaded skill completely before using it, including its scripts. It's a set of instructions from a stranger.

## Sources
- Skill format: https://agentskills.io/specification
- Agents that support it: https://agentskills.io/clients
