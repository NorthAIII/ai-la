# AI'la

**Learn AI with your own AI, at your own level.**

> **Draft.** This page is a translation draft. The lessons and the teacher's rules are in Turkish for now; an English
> version is planned but has not been started.
>
> **Status:** in testing (December 2026). Eight lessons are written, all marked as drafts. They were tried with
> students played by an AI; only Lesson 1 has been done with a real student.

Learn on your own computer, with your own AI subscription, using your own work. Free and open.

*(The name is a Turkish pun: "AI'la" means "with AI" and sounds like "gazla", "step on the gas".)*

## Who it is for

Anyone who is new to AI, thinking about starting, or using it without a method. The goal is to use the AI you already
have properly, and to keep improving. You don't need to be a programmer.

## Why

Much of what is sold as AI training sells a dream: "become an expert in 30 days", "ready-made prompt pack", "earn this
much a month". The way to learn to work with AI is to give it a real task and see what goes wrong and why. This
repository does that:

- **Your AI is the teacher.** You open the repository in your own tool and it gives the lesson. We only wrote the lesson
  plans and the teacher's rules.
- **Lessons come from your work.** Examples and homework use your real tasks. Only two lessons add a ready-made exercise
  with mistakes planted in it, so that you find them yourself.
- **Short and regular.** You choose the length: 10 minutes a day is fine, so is an hour or two. A lesson takes 20–35
  minutes; if you have less time, the teacher splits it over two days. Each lesson ends with a few quiz questions, and
  every answer is corrected with the reason.
- **No promises.** The teacher says "I don't know" when it doesn't, and doesn't hide the tool's limits.
- **Your progress stays with you.** Your answers and notes are kept on your computer (the `ilerleme/` folder, Turkish for
  "progress"). They don't go to GitHub or to us. But the teacher is your AI, so whatever it reads and writes goes to
  that tool's company, like any other chat. Don't put customer names or confidential work information in your notes.

## What you need

- **A paid AI plan** (about $20 a month, for example a paid Claude or ChatGPT plan). The lessons cost nothing extra, but
  they use up part of your plan's usage allowance. Free plans are not supported.
- **That tool's desktop app**, one that can work with a folder (for example the Claude desktop app or the Codex app). A
  chat window in the browser is not enough: the teacher has to read the rules in this folder and write your progress to
  a file.

Where it has been tried:

| Tool | Status |
|---|---|
| Claude Code (Linux; last tried with version 2.1.356, 25 December 2026) | Introduction and Lesson 1 with a real student; all eight lessons with AI-played students |
| Claude desktop app (Code tab, Cowork) | Not tried |
| Codex app | Not tried |

If you try it in another tool, tell us how it went under **Issues** and we will add it here.

## Getting started

1. Make a new, empty folder on your computer (for example `ai-la` inside Documents) and choose **that folder** in your AI
   app.
2. Paste this sentence:

       Read https://raw.githubusercontent.com/NorthAIII/ai-la/main/KURULUM.md and follow its steps in order. Talk to me in English.

3. Approve when it asks. The lessons are downloaded into that folder and the introduction starts in the same chat.

After that, open the same folder each day and type `ders` ("lesson"). On a bad day type `kısa` ("short", 5 minutes); to
see your progress type `durum` ("status").

In the introduction the teacher says briefly what it is and then gets to know you: what you do, what you use AI for, what
you want to learn, and when and how long you can study.

**Three things to know:**
- The sentence above makes your AI do what a page on the internet says. Only do that for an address you trust. To see the
  steps first, read [KURULUM.md](KURULUM.md) ("setup", in Turkish); it is shorter than a page.
- Choose only this folder in the app, not your whole Documents folder. Stay in the mode that asks before changing files.
- Setup has been tried only on Linux with Claude Code. If you get stuck on Windows or Mac, tell us under **Issues**.

**To set it up by hand:** `git clone https://github.com/NorthAIII/ai-la.git` (no Git? use **Code → Download ZIP** on this
page), open the folder in your app and type `başla` ("start") in a new session. If you used the ZIP, you will also update
by hand.

## Updating

Run `git pull` in the folder as new lessons arrive (or ask your AI to "update the lessons"). `ilerleme/` is kept out of
Git, so updating does not delete it.

## Lessons

| Lesson | What you end up with |
|---|---|
| 1. Why does AI forget you? | An opening file for your own work |
| 2. How does AI work, and why does it make things up? | A question you often ask, rewritten to lower that risk |
| 3. Which tasks to hand over, and which not to | A list of your own tasks: which to hand over, which to split |
| 4. Describing a task well | A task description you really sent, and its blank template |
| 5. What do you check when it says "done"? | A three-point checklist for your own work |
| 6. What not to share | The information in your work in three groups: never, clean first, fine |
| 7. Where does your usage allowance go? | A handover note that moves a task to a new chat |
| 8. Reviewing your own use, and keeping on learning | The one habit you will try next week |

The lesson files also contain the answers. If you are a student, don't open them; take the lesson from the teacher,
and open the `alistirma/` ("exercise") folder only when the teacher asks you to.

## License

To be chosen before the announcement.
