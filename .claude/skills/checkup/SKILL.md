---
name: checkup
description: Use when the user says "checkup", "how is my OS doing", "what should I improve", "what should I automate next", at the end of setup, or once a month. Rates the 4 layers (Knows, Reaches, Does, Runs) from real evidence in this folder, compares with the last checkup, and gives one next step.
---

# Checkup

Look at the files first. Ask only what the files can't tell you.

## 1. Rate the 4 layers
Each layer gets a level from 0 to 3, based only on what you can point to. Write the evidence next to each level.

| Layer | 0 · Empty | 1 · Started | 2 · Working | 3 · Strong |
|---|---|---|---|---|
| **Knows** | `about-me.md` is still the template | about-me filled | + `goals.md` and `voice.md` | + `people.md` and at least 1 decision logged |
| **Reaches** | no tool connected | 1 area connected in `tools.md` | email and calendar | 4 areas or more |
| **Does** | no command has run | `today` has run (a note in `daily/`) | `today`, `inbox` and `week` have run | + at least 1 command made with `teach` |
| **Runs** | nothing scheduled | 1 scheduled task | "Plan my day" every morning | + a command the user made runs on a schedule |

A command made with `teach` is any folder in `.claude/skills/` other than setup, today, inbox, week, teach and checkup. For Runs, check the scheduled tasks you can see in the app; if you can't see them, ask once.

## 2. Compare
If `checkups/` holds an earlier file, compare each layer (up, same or down) and say why.

## 3. One next step
The layers build on each other, so the step is in the **lowest layer, counting from Knows**. One step, small enough for today, and offer to do it now:
- Knows: the most useful missing fact, asked as one question.
- Reaches: the one tool to connect, and where. For a tool with no connector: research its API into `references/`, and a `.env` file with an empty key for the user to fill in.
- Does: ask, one at a time: What did you do 3 times or more this week? What did you copy from one app into another? What do you put off because it's boring? Pick the answer that saves the most hours, cut what doesn't need doing, and offer `teach` for the first step.
- Runs: which command should run on a schedule, and when.
If every layer is at 3, offer to make their most-used command faster or to schedule it.

## 4. Save
Write `checkups/<YYYY-MM-DD>.md` with the levels, evidence, comparison and next step. Then tell the user the 4 levels in one line and the next step, and ask: "Shall we do it now?"
