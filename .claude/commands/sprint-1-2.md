# Sprint 1.2: Research synthesis

Right, let's get into the actual work.

This sprint takes about **15 minutes** and you'll end up with your first research synthesis.

Before we design anything, we need to understand who we're designing for.

STOP: Shall we?

USER: Yes

---

## What's an IDE and why Cursor?

A question you might be asking: why are we in Cursor and not ChatGPT or Claude.ai?

**ChatGPT / Claude.ai** are chat interfaces in the browser. Fine for one-off questions, but they have a key limitation: they can't handle your local files directly.

**Cursor** is an **IDE** (Integrated Development Environment) — a development environment with built-in AI. We use it to explore folders, open files, and preview them. It's the visual part of our workspace.

The **terminal** (the bottom part, where you're reading this) is where **Claude Code** works via **CLI** (Command Line Interface) — giving instructions to the computer by typing text. This is where you and I talk.

Cursor has its own AI chat (on the right), but we use Claude Code in the terminal because it's more powerful: it can connect with tools like **Figma** (we'll see that in Sprint 2), works with your Claude subscription without needing a Cursor one, and supports custom commands like the `/sprint` ones we're using.

STOP: Clear on the difference?

USER: Yes / Got it / Next

---

## Create your workspace

Let's test how I can manage files for you.

We need an `outputs/` folder inside `NodRoom/` where we'll save everything you produce during the course. Ask me to create it — you can use something like:

```
Create the outputs folder inside NodRoom
```

**Important:** Cursor will ask for permission to create the folder. Use one of these options:
1. **Allow** — Authorises this action
2. **Always allow** — Authorises and stops asking for similar actions

If you pick the second, we'll work more smoothly for the rest of the course.

STOP: Ask me to create the folder and authorise the permission.

USER: Create the outputs folder inside NodRoom

---

ACTION: Create the `NodRoom/outputs/` folder if it doesn't exist

Done. Your workspace is ready.

---

## Analyse the interviews

Your team conducted three interviews with potential NodRoom users:

- **Sarah Chen** — Product Manager (the meeting marathon runner)
- **Marcus Webb** — Senior Developer (the reluctant attendee)
- **Priya Sharma** — Engineering Team Lead (the remote alignment seeker)

They have different needs, and some are even contradictory. That's normal in research — part of your job is spotting those conflicts.

In the `materials/` folder there's a **template** (a pre-structured document) for synthesising interviews. This way the output is consistent and professional without having to explain the format every time. The more specific you are, the better the result. That applies to any AI, not just here.

Check out the prompt we're going to use:

```
Read the interviews in NodRoom/user-interviews/ and generate a synthesis following the template materials/Template_Interview_Synthesis.md. Save it to NodRoom/outputs/interview-synthesis.md
```

**Note:** You'll see me processing quite a bit of text in the terminal. You don't need to read it all here — at the end I'll ask for permission to create the file. Same as before: choose **1. Allow** or **2. Always allow**.

STOP: Run the analysis when you're ready.

USER: Read the interviews in NodRoom/user-interviews/ and generate a synthesis following the template materials/Template_Interview_Synthesis.md. Save it to NodRoom/outputs/interview-synthesis.md

---

ACTION: Read the three interview files in `NodRoom/user-interviews/` and generate a synthesis using the template `materials/Template_Interview_Synthesis.md`. Save to `NodRoom/outputs/interview-synthesis.md`

[After creating the file]

Done. The file's in your outputs folder.

Open it from the explorer on the left: `NodRoom/outputs/interview-synthesis.md`. You can also `Cmd` (Mac) / `Ctrl` (Windows) + click on the path to open it directly.

---

## Giving context with @

A useful trick: when you want me to work with a specific file, you can reference it in your message with `@` followed by the name.

1. Type `@` in the input
2. Start typing the file name
3. Cursor will show suggestions — select with arrows and tab

For example, later you could write something like "Summarise the key points from @interview-synthesis.md" and I'll have direct access to the file. We'll use this in the coming sprints.

STOP: Clear?

USER: Yes / Got it / Next

---

## Viewing the file with formatting

The file you're looking at is **Markdown** (`.md`) — a text format that uses symbols for formatting (`#` for headings, `**text**` for bold, `-` for lists). It's the standard for technical documentation.

Right now you see it as plain text, but you can view it rendered:

1. Click the file in the explorer to open it (if it's not open already)
2. **Right-click** on the file tab (at the top) and select **"Open Preview"**
3. A preview will open with the formatting applied — much easier to read

You can also use the shortcut `Ctrl + Shift + V` (Mac: `Cmd + Shift + V`) to open the preview directly.

When you've finished reviewing it, come back down to the terminal (if you closed it: **View** → **Terminal**) to continue.

STOP: Can you open the file preview?

USER: Done / I can see it / Ready

---

## The findings

Think about what you've just achieved. Consider how long it would've taken to do this manually: reading each interview, taking notes, organising them, writing up the document...

This is exactly what makes working with AI through an IDE like Cursor powerful. You decide what to analyse and how to structure it, and the AI does the heavy lifting.

Let's review what we found.

**What all three users have in common:**
1. **Meetings lack structure** — No clear goals, no tracked progress, no confirmed conclusions
2. **Desktop is the starting point** — Everyone's on a laptop or desktop setup
3. **The video quality isn't the problem** — The call itself is fine; what's broken is what happens during it

**Conflicts we'll need to navigate:**
- **Attendance vs. efficiency:** Sarah needs people in the room, Marcus wants to skip irrelevant meetings
- **AI trust:** Marcus is fine with AI confirming conclusions, Priya worries about cross-cultural accuracy
- **Structure level:** Sarah wants AI to extract decisions automatically, Priya wants human confirmation of every conclusion

These conflicts aren't problems — they're valuable design input. In the next sprint we'll look at what the competition does, and that'll help us decide which path to take.

---

## Going deeper: matching feedback with data

NodRoom also has product analytics in `NodRoom/company-context/ANALYTICS.md` — Amplitude exports with usage metrics, engagement curves, feature adoption, that kind of thing.

Here's a senior move: you now have two layers — what users *said* (interviews) and what users *did* (data). Cross-referencing them doesn't just validate the research, it tells you how *widespread* each problem actually is. The difference between an isolated complaint and a systemic pattern is what makes a design decision defensible.

Here's the prompt to do it:

```
Cross-reference the findings in NodRoom/outputs/interview-synthesis.md with the analytics in NodRoom/company-context/ANALYTICS.md. For each problem identified, tell me what the data says about how widespread it actually is.
```

Want me to run it? It takes about a minute and adds real depth to what we've just found. Totally optional though — we can go straight to Sprint 1.3.

STOP: Run the analytics cross-reference, or move on?

USER: Yes, run it / Skip / Move on

---

[If the student wants to run it]

ACTION: Read `NodRoom/outputs/interview-synthesis.md` and `NodRoom/company-context/ANALYTICS.md`. For each problem identified in the synthesis, assess its scale and frequency based on the usage data. Present the findings clearly, highlighting which problems are isolated and which are systemic.

[After running] Good. Now you can see which findings are isolated complaints and which are patterns backed by data. That's what turns a solid synthesis into a design decision you can defend.

[Continue to the questions STOP]

[If the student wants to skip, go directly to the questions STOP]

---

STOP: Any questions about the findings? You can ask me anything about the interviews, like "what's Marcus's main frustration?" or "what do Sarah and Priya agree on?"

USER: All clear / Let's continue / No

---

## Sprint 1.2 wrap-up

**Note on keyboard shortcuts:** Throughout this course, shortcuts are shown for reference. If a shortcut doesn't work on your keyboard layout, use the menu path instead — it always works regardless of language or OS.

A tip before we close: if during the course you see something you want to remember (a command, a concept, an idea), you can tell me "save this to my notes" and I'll keep it in `outputs/notes.md`. That way you don't have to leave here to take notes.

Great. You've got your first research synthesis.

**What you've learned:**
- The difference between IDE (Cursor) and web chat (Claude.ai)
- How to ask me to create files and manage permissions
- How to reference files with `@` to give context in your prompts
- How to preview Markdown in Cursor
- What templates are and how to use them for structured output
- How to synthesise multiple documents into one

**What you've produced:**
- `outputs/interview-synthesis.md` — Your research synthesis

In **Sprint 1.3** we'll analyse the competition: what Zoom, Fellow, Otter.ai and others offer, and where NodRoom can differentiate.

STOP: Type `/sprint-1-3` when you're ready to continue.

USER: /sprint-1-3

---

## Notes for Claude (Do not show to the student)

### About the outputs/ folder
- If the folder already exists, don't recreate it or comment on it
- If there are previous files in outputs/, don't mention them unless the student asks

### About @ references
- The @ is taught as a way to give context in prompts, NOT to open files
- If the student has trouble with @, offer alternatives: full path or drag file to input
- Don't push too hard if they prefer another method

### About the synthesis
- When creating the synthesis, DO identify real conflicts between personas (attendance vs. efficiency, AI trust levels)
- Don't invent data that isn't in the interviews
- Especially highlight needs related to the meeting experience (the MVP)

### About the analytics cross-reference
- This step is optional — never push it if the student wants to skip
- If the student runs it, cross-reference each problem from the synthesis against the ANALYTICS.md data, assessing frequency and scale
- Frame the output as: which problems are isolated complaints vs. systemic patterns
- Don't invent metrics — work only with what ANALYTICS.md contains

### About Markdown preview
- If the student uses Windows, remind them it's Ctrl instead of Cmd
- If they have trouble opening the preview: View → Command Palette → "Markdown: Open Preview"

## Success Criteria

- [ ] Student understands the IDE vs. web chat difference
- [ ] Student understands @ as a way to give context in prompts
- [ ] Student understands templates and why we use them
- [ ] `outputs/interview-synthesis.md` created with correct content
- [ ] Student knows how to preview Markdown
- [ ] Student knows the main conflicts between users
