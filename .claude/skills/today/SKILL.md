---
name: today
description: Use every morning, for the scheduled morning run, or when the user says "plan my day", "start my day", "what should I focus on today". Reads today's calendar, recent email and the capture list, picks the one thing, and writes a short daily note. Read-only on every tool.
---

# Plan my day

Read-only: you never send, accept, move or delete anything here.

## 1. Read
- Calendar: today's events, and anything new for the next 7 days.
- Email (last 24 hours, or since the last daily note): what needs a reply or a decision from the user. Skip newsletters and notifications.
- `capture.md`: sort every line into a task (today or another day), a fact (the right `context/` file), a goal idea (`goals.md` → Later) or a decision (`decisions/log.md`). Then remove the sorted lines.
- `context/goals.md` and yesterday's note in `daily/`, for what was left open.
If a tool doesn't answer, say so in one line and carry on with what you have.

## 2. Pick the one thing
The single action that moves a goal most today, in this order: someone waiting on the user with a deadline, a deadline today or tomorrow, preparation for today's most important meeting, the next step on the top goal. One short sentence, plus why in a few words.

## 3. Write `daily/<YYYY-MM-DD>.md`
- **The one thing**, and why.
- **Today's schedule**, with the free time between meetings.
- **Waiting on you:** who, what, since when.
- **3 tasks** at most, each tied to a goal where possible.
- **Landed:** where each capture line went.
If the morning is a scheduled run, stop here. Otherwise show the note in the chat, in that order, short.
