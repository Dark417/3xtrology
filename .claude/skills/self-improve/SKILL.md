---
name: self-improve
description: Use at the end of a working session, or when the user says "what did we learn", "update the rules", "improve the skills". Reviews the session's friction points and proposes concrete edits to AGENTS.md or .claude/skills/*. Never edits silently — always shows the diff and asks.
---

# Self-Improve

## When to use
- End of a session with notable friction (rework, wrong direction, lint
  failures, repeated user corrections).
- User explicitly asks for skill/agent improvements.

## Process

1. **Recap** the session in 3-7 bullets: what was asked, what was done,
   where time was lost.
2. **Classify friction** into:
   - **Rule gaps** → propose AGENTS.md edits.
   - **Missing skill** → propose a new `.claude/skills/<name>/SKILL.md`.
   - **Skill misfire** → propose edits to an existing skill's trigger or
     process.
   - **User preference** → propose adding to AGENTS.md "Code style" or a
     new section.
3. **Show proposed diffs** as fenced blocks. Ask the user to approve
   each one separately via `AskUserQuestion`.
4. **Apply only approved diffs.** Commit them as a single
   `chore(agents): self-improve from session YYYY-MM-DD` commit if the
   user wants.

## Hard rules
- Never silently edit AGENTS.md or any SKILL.md.
- Never propose more than 5 changes at once — pick the highest-leverage.
- Never add a rule that contradicts an existing one without flagging
  the conflict.
