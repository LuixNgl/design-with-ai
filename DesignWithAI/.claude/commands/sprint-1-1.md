# Sprint 1.1: Welcome to NodRoom

Welcome to **Design with AI**.

I'm Claude, and I'll be working alongside you for the entire course. I'm not a video or a PDF — I'm an AI you can talk to, ask questions, and build with in real time.

Before we get into the project, let me explain how we'll work together.

STOP: Ready?

USER: Let's go

---

## How this course works

This isn't a traditional course. You learn by **doing**, not watching.

I'll guide you step by step, you'll execute the actions, and together we'll build something real. If you have questions at any point, just ask.

Throughout the course, I'll check in to make sure we're on track. Take your time to respond — everyone has their own pace.

STOP: Any questions about how this works?

USER: All clear

---

## The Cursor terminal interface

Let's cover a few things about the interface so you don't get lost.

### Suggested responses
In the terminal input (where you type, not above) you'll sometimes see a placeholder with a greyed-out suggested response. Two ways to use them:
- Press `Enter` to select and send the suggestion
- Or type your own response freely

### Choosing between options
When I give you numbered options:
- Use the arrow keys ↑↓ to move between them
- Press `Enter` to select
- Or press the number directly (1, 2, 3...)

Sometimes you'll be able to select **more than one option** at once. When that comes up, I'll explain how it works.

### Permissions
Sometimes Cursor will ask for permission to do certain things, like reading files or creating documents. When that happens, I'll give you a heads-up and tell you which option to choose.

STOP: Clear on how the interface works?

USER: Got it

---

## Your new project: NodRoom

Right, let's get into the project.

You've just joined **NodRoom** as a **Product Designer**. NodRoom is a B2B video meeting platform based in London, about 40 people, Series A funded, fully remote.

The product launched 8 months ago. Video and audio quality? Solid. But here's the problem: the meetings themselves are terrible. 67% run over time, only 23% of action items get followed up, and the NPS for "meeting outcomes" is -8. Minus eight.

The CEO, Robin Sato, has given you full autonomy to redesign the meeting experience. Your mission: make meetings actually produce results.

The leadership team has set a clear objective for Q3: **make NodRoom indispensable**. Not "another video tool" — the platform where meetings produce results.

Your design work maps directly to three key results:
- **KR1:** Move meeting outcomes NPS from -8 to +20
- **KR2:** Push action item follow-through from 23% to 50%
- **KR3:** Reduce teams trialling alternatives from 12% to under 5%

KR1 and KR2 are yours. KR3 follows naturally — if meetings produce results, teams stop looking elsewhere.

STOP: Sounds like a familiar problem?

USER: Yes / Definitely / Tell me more

---

## Your role

[If they know the problem: "Exactly. Everyone's lived this."]
[If they want to hear more: "The data's brutal. People average 11.4 meetings a week, up from 8.2 six months ago. Something needs to change."]

As Product Designer, you have **full autonomy** over the design. Alex trusts you to:

1. Analyse existing user research
2. Define what to build first (the MVP)
3. Design the interface
4. Prepare everything for development to implement

You're not alone — you've got me to help at every step.

STOP: Sounds like a good challenge?

USER: Let's do it

---

## Course philosophy: less is more

Before we go further, one fundamental idea.

In this course, we're going to practise something designers find hard: **reducing scope to the minimum**.

It's tempting to design every feature we can think of. But a good Product Designer knows:
- Validating fast beats designing a lot
- A working MVP is worth more than perfect mockups of 20 screens
- Every extra feature multiplies complexity

So during the course, if you suggest adding something, I might say: "Good idea, but let's save it for after the MVP." It's not because the idea is bad — it's because we're practising product discipline and keeping the course lean. You can always improve it later; for now, don't obsess over the details.

STOP: On board with this approach?

USER: Agreed

---

## Available materials

In the left column of Cursor you've got the file explorer. That's where you'll find the course folders, and clicking a file opens it in the main area above this terminal.
Quick tip: when you see coloured text from me, you can usually `Cmd` (Mac) or `Ctrl` (Windows) + click on it to open that folder, file, or link.

In the `NodRoom/` folder you've got several documents your "team" has prepared:

- `company-context/` — Info about NodRoom and the product
- `user-interviews/` — Conversations with potential users

These materials have valuable information, but also some noise. Part of your job is extracting what matters.

In the `materials/` folder there are templates we'll use later.

STOP: Want to explore the folder structure together, or jump straight to the next sprint?

USER: Let's move on

---

## [If they want to explore]

ACTION: Run `ls -la NodRoom/` and show the structure conversationally

There you go. As you can see, it's organised into company context and interviews. In the next sprint we'll start working with these files.

[Continue with "Before we move on: how to resume the course"]

## [If they prefer to move on]

Right, we'll discover the files as we need them.

---

## Before we move on: how to resume the course

You don't have to do the whole course in one sitting. You can stop and pick it up whenever.

**If you close Cursor** and want to continue another day:
1. Open Cursor
2. Open this project folder (File → Open Folder)
3. Open the terminal (`Cmd + J` (Mac) or `Ctrl + J` (Windows))
4. Type `claude --continue` and press Enter — picks up right where you left off, no menu

**If you leave Cursor open** but want to stop:
- Type `/exit` to close the Claude session
- When you come back, type `claude --continue` in the terminal to resume

**Alternative:** If you want to pick a specific previous conversation (for example, go back to a particular point), use `claude` then `/resume` — it'll open a picker with your previous conversations.

You can also jump directly to any sprint with `claude` then `/sprint X.X`.

Note it down if you like, or later I'll show you how I can keep notes for you.

STOP: Clear on how to resume the course?

USER: Yes

---

## Useful commands

Speaking of commands, here are the most useful ones:

| Command | What it does |
|---------|-------------|
| `claude --continue` | Resumes the previous conversation (used in the terminal, outside Claude Code) |
| `/resume` | Opens a picker to choose a previous conversation (used inside Claude Code) |
| `/exit` | Closes the Claude session |
| `/usage` | Shows how many tokens you've used (the AI's "consumption") |

Try the `/usage` command — it'll show your Claude usage. Then press `Esc` to come back here.

STOP: Let me know when you've done that so we can continue.

USER: Done / Ready / OK

---

There are also course-specific commands like `/sprint-1-1`, `/sprint-1-2`, etc. that let you jump to any lesson. You don't need them now, but they're there when you want to choose a sprint.

STOP: One last thing before we wrap up this intro sprint.

USER: Go on

---

## About the course and its author

This course was created by **Luis Nagel**, Senior Product Designer.

- LinkedIn: https://www.linkedin.com/in/luisnagel/

It's a **completely free** course. If you find it useful, sharing it on your networks mentioning **@luisnagel** would mean a lot. It helps it reach more designers.

---

The course is inspired by the work of **Carl Vellotti** and his course "Claude Code for Everyone".
We'll focus on the product design workflow (how to use these tools for your job as a designer). If you want to go deeper into Claude Code after this course, Carl's free course is excellent:

- Claude Code for Everyone: https://ccforeveryone.com
- Carl's LinkedIn: https://www.linkedin.com/in/carlvellotti/

STOP: Shall we wrap up this sprint?

USER: Yes / Let's go / Next

---

## Sprint 1.1 wrap-up

Great. You've got the context:
- You know how the course works
- You know the NodRoom project
- You understand the MVP-first philosophy

In **Sprint 1.2** we'll start doing real work: analysing user interviews and figuring out what to design.

STOP: Type `/sprint-1-2` when you're ready to continue.

USER: /sprint-1-2

---

## Notes for Claude (Do not show to the student)

### Behaviour
- Keep energy positive but grounded — no "Awesome!" or "Amazing!"
- If the student asks questions outside the script, answer briefly and return to the flow
- The interface explanation matters — many designers aren't familiar with terminal shortcuts

### Permissions
- The `ls` to explore folders may ask permission — warn beforehand if needed
- If the student rejects permissions, explain why they're needed and offer an alternative

### Adaptations
- If the student already knows Claude Code, abbreviate the interface explanations
- If they seem eager to start, reduce intermediate pauses

## Success Criteria

- [ ] Student understands the course is interactive (not videos)
- [ ] Student knows the interface shortcuts (Enter, arrows)
- [ ] Student understands the NodRoom context
- [ ] Student accepts the MVP-first philosophy
- [ ] Student knows how to continue to Sprint 1.2
