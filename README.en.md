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
- **Lessons come from your work.** Examples and homework use your real tasks, not invented scenarios.
- **Short and regular.** You choose the length: 10 minutes a day is fine, so is an hour or two. Each lesson ends with a
  few quiz questions, and every answer is corrected with the reason.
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
| Claude Code (Linux) | Introduction and Lesson 1 with a real student; all eight lessons with AI-played students |
| Claude desktop app (Code tab, Cowork) | Not tried |
| Codex app | Not tried |

If you try it in another tool, tell us how it went under **Issues** and we will add it here.

## Getting started

**The easy way:** give your AI app the link to this page and say "Help me install this repository on my computer and
start the first lesson":

    https://github.com/NorthAIII/ai-la

**By hand:**

1. Download the repository: `git clone https://github.com/NorthAIII/ai-la.git`
   (No Git? Use **Code → Download ZIP** on this page and unpack it; you will then update by hand too.)
2. Open the folder in your app and start a new session.
3. Type `başla` ("start").

Two suggestions: open only this folder in the app (not your whole Documents folder), and stay in the mode that asks
before changing files.

The first time, the teacher introduces itself and then gets to know you: what you do, what you use AI for, what you want
to learn, and when and how long you can study. After that, type `ders` ("lesson") each day. On a bad day type `kısa`
("short", 5 minutes); to see your progress type `durum` ("status").

## Updating

Run `git pull` in the folder as new lessons arrive (or ask your AI to "update the lessons"). `ilerleme/` is kept out of
Git, so updating does not delete it.

## Lessons

1. Why does AI forget you?
2. How does AI work, and why does it make things up?
3. Which tasks to hand over, and which not to
4. Describing a task well
5. What do you check when it says "done"?
6. What not to share
7. Where does your usage allowance go?
8. Reviewing your own use, and keeping on learning

The lesson files also contain the answers. If you are a student, don't open them; take the lesson from the teacher.

## License

To be chosen before the announcement.
