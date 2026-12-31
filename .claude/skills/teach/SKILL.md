---
name: teach
description: Use when the user says "teach you to …", "every time I …", "turn this into a command", "can you do this for me from now on", or asks for the same kind of thing a third time. Turns a task they repeat into a new command saved in this folder.
---

# Teach

## 1. Interview (one question at a time)
1. What's the task, and how often do you do it?
2. Walk me through how you do it today, step by step. What do you look at, and what do you decide?
3. What does "done" look like? A draft, a file, a message, a list?
4. Where do the inputs come from (which tool, file or person), and where does the result go?
5. What should it never do?
6. Should it check with you halfway, or run start to finish?
If they already did the task with you in this chat, use that run and ask only what's missing.

## 2. Shrink it
Before writing, suggest cutting any step that doesn't need to exist, and doing the rest with the simplest method (a template or a rule before AI). If the task is big, build the first part only.

## 3. Write the command
Create `.claude/skills/<short-name>/SKILL.md`:
- Front matter: `name`, and a `description` that says what it does and the exact phrases that should trigger it.
- The steps, numbered, with the files and tools to use, and the format of the result.
- The rules: what it never does, and that anything leaving the user's hands waits for their yes.
- If it needs long reference material (an API, a style guide, examples), put it in a file next to the command and say in which step to read it.
Add one line to "Commands I made" in `CLAUDE.md`.

## 4. Run it once
Run it with the user watching, on real input. Ask what to change, then update the command, not just the result. Tell them: "When something comes out wrong, say: update the command so this doesn't happen again."
