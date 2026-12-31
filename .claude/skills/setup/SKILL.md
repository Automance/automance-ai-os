---
name: setup
description: Use on first launch, when context/about-me.md is still empty, or when the user says "set me up", "start setup" or "redo my setup". A 15-minute interview that checks their tools, fills the context files and learns their writing voice.
---

# Setup

About 15 minutes. Friendly and quick, one question at a time, each with a short example answer. Ask in the language they write in. Never ask for something you can read from their tools.

## 1. Welcome
In one message: what will happen (check their tools, 7 questions, learn their voice, a first test), and the one rule: you prepare, they decide what leaves.

## 2. Check their tools
Try each connector that answers with one small read: email (search 1 thread), calendar (today's events), notes and documents (Notion, Google Drive), chat (Slack, Teams), tasks (ClickUp, Asana, Linear…), meeting notes (Fathom, Fireflies…). Show a short table of what works. Write it in `context/tools.md`. For tools they use that aren't connected, tell them where to connect them (Claude app → Settings → Plugins → Connectors) and carry on. Setup works with no connector at all.

## 3. The interview
Use what you found in their tools to suggest answers ("Your calendar shows a weekly team call. Is that your main team?").
1. Your name, and what you do: your job, your studies or your business.
2. Your main responsibilities, and what a normal week looks like.
3. Your top 3 goals for the next 90 days. Anything else goes on a "Later" list.
4. The people you work with most, and how you talk to them.
5. The tools you use that I haven't seen yet.
6. How you like answers: short or detailed, which language, anything to always or never do.
7. What you'd love to stop doing. Then: "Talk me through a normal day, out loud if you like (on a Mac, press fn twice to dictate)."

From answer 7, list the tasks that repeat, with how often and how long, ranked by hours a week. For the top one, say which command covers it or offer `teach` after setup.

## 4. Learn their voice
If email is connected, read 15 to 30 of their **sent** emails from the last 3 months, skipping one-line replies. Otherwise ask them to paste 2 or 3 things they wrote recently, unedited. Write `context/voice.md`: greeting and sign-off, tone, typical length, phrases they repeat, words they never use, and any difference between how they write to different people. Show a 3-line summary and ask "Sounds like you?"

## 5. Write the files
`context/about-me.md`, `goals.md`, `people.md`, `tools.md`, `voice.md`, keeping the templates' headings. First line of `decisions/log.md`: today's date, "Set up my AI OS". Put the repeating tasks from step 3 in `capture.md`.

## 6. The test
Tell them to ask, in a new message: "What should I focus on this week?" Answer from their files and tools, naming real goals, people and dates. Then run `checkup` once and show the result.

## 7. What's next
The commands to try first ("Plan my day", "Do my inbox", "Weekly review"), and offer to schedule "Plan my day" each morning: in the Claude app, More → Scheduled → New → Set up manually, then under Advanced settings turn on "Only on this computer" and pick this folder (a cloud task can't see local files). It runs only while the computer is on and awake. Create nothing without their yes.
