# Automance AI OS

Your first real AI build: a folder that turns the Claude desktop app into your own AI operating system. It knows who you are and what you're working on, it can reach your email, calendar and notes, it finishes recurring work for you, and it keeps running while you do something else.

It works for anyone: students, employees, creators, freelancers, business owners. A setup interview adapts it to you.

## The 4 layers
| Layer | What it means | Where it lives |
|---|---|---|
| **Knows** | Who you are, your goals, the people around you, how you write | `context/`, `decisions/` |
| **Reaches** | The tools it can read: email, calendar, notes, chat, tasks | Connectors in the Claude app, listed in `context/tools.md` |
| **Does** | The jobs it finishes for you | Commands in `.claude/skills/` |
| **Runs** | What happens without you asking | Scheduled tasks in the Claude app (with "Only on this computer" on) |

Each layer needs the one before it. Say "Checkup" any time to see where you stand and what to do next.

## Install (no terminal)
1. Install the [Claude desktop app](https://claude.ai/download) and sign in. The Code tab needs a paid plan.
2. On this page, click **Code → Download ZIP** and unzip it into your Documents folder.
3. In the Claude app, open the **Code** tab, click the folder name under the message box, choose **Open a folder** and pick the unzipped folder. Click **Trust workspace**.
4. In the app's settings, open **Plugins → Connectors** and turn on your email and calendar. Notes, chat and task tools are optional.
5. Type **Set me up**.

## Commands
| Say | What happens |
|---|---|
| "Set me up" | The first interview: who you are, your goals, your voice |
| "Plan my day" | The one thing for today, your schedule, who's waiting on you |
| "Do my inbox" | Sorts what needs you and drafts replies in your voice |
| "Weekly review" | What moved, what slipped, next week's 3 priorities |
| "Teach you to …" | Turns a task you repeat into a new command |
| "Checkup" | Rates the 4 layers and gives one next step |

## The rule
It prepares, you decide. It can write drafts, but it never sends, posts, deletes or moves anything without your yes.

## Your data
Everything is plain text files in this folder on your computer. Another assistant can read the same folder: `AGENTS.md` points it to the same instructions.

---

Built by [Automance](https://www.automance.fr/). We help businesses replace repetitive work with AI. If you'd like us to set this up in your company, [work with us](https://www.automance.fr/).
