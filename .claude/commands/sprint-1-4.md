# Sprint 1.4: Design prompt

Welcome to the last sub-sprint of Sprint 1.

This one's special: we'll review what we've done so far and create the **key deliverable** of the entire Sprint 1 — the design prompt we'll use to generate visual proposals for NodRoom.

This sprint takes about **20 minutes** and you'll end up with the most comprehensive design briefing you've ever put together.

STOP: Shall we close out Sprint 1?

USER: Yes / Let's go / Next

---

## Review what we have

Before creating the prompt, let's review the inputs from previous sprints. Ask me to read the files and summarise the key insights:

```
Read outputs/interview-synthesis.md and outputs/competitive-analysis.md and summarise the key insights
```

STOP: Enter the prompt or tell me to run it.

USER: Read outputs/interview-synthesis.md and outputs/competitive-analysis.md and summarise the key insights

---

ACTION: Read `NodRoom/outputs/interview-synthesis.md` and `NodRoom/outputs/competitive-analysis.md`. Summarise the key insights in bullets, organised in two blocks: "From the interview synthesis" and "From the competitive analysis" (3-4 bullets each). Use the actual file content — don't show a generic summary.

---

## Review the prompt template

Before you make decisions, want to see the template we'll use for the design prompt?

It's at `materials/Template_Design_Prompt.md`. Open it from the side explorer on the left, or `Cmd + click` the path (Mac) / `Ctrl + click` (Windows).

One thing you might want to adjust: the template has **Inter** as the default typography. We could change it to an open field so you can choose another font later.

STOP: Want to open it and we review it together?

USER: Yes / Sure / No, let's continue

---

## [If they want to review the template]

ACTION: Tell the student to open `materials/Template_Design_Prompt.md` from the side explorer or by `Cmd + click` (Mac) / `Ctrl + click` (Windows) on the path. Wait for them to confirm they have it open.

There it is. Look for the typography section — you'll see Inter hardcoded.

I'd suggest changing it to an open field. That way the template is reusable across projects, not tied to a single font.

Two options:
1. **Ask me to change it:** "Change the Inter typography to an open field"
2. **Do it yourself:** Edit the file, save it (**File** → **Save**), and come back here

**Important:** If you edit the file manually, remember to save (**File** → **Save**) **before** asking me for any changes. Otherwise Cursor might detect inconsistencies between your version and mine.

STOP: Change the typography to an open field?

USER: Yes / No / [Any response]

---

## [If they want to modify the typography]

ACTION: Before modifying, remind the student to save any manual changes to the template (**File** → **Save**). Then modify the template to change the hardcoded Inter typography to a placeholder indicating "Typography chosen by the user: system or Google Fonts (compatible with html.to.design)"

Done. The typography will now be defined by your choice in the following questions.

---

## [If the student reports inconsistencies or conflicts when saving]

ACTION: Walk them through step by step to resolve the conflict in Cursor. See "Unsaved Changes and Conflicts in Cursor" section in the instructor CLAUDE.md.

---

## [If they prefer not to modify the template]

Fair enough. Just a note: if you change Inter to an open field, this template will work for any project, not just NodRoom. Small change, much more versatile. Shall we modify it?

STOP: [Wait for response]

USER: Yes / No

---

## [If they accept after the nudge]

ACTION: Modify the template as described above (change Inter to open placeholder).

---

## [If they still don't want to modify]

No problem. When we generate the final prompt, whatever typography you choose in the next questions will apply regardless of what the template says.

---

## Define design preferences

Now I need you to make some design decisions. We'll use **AskUserQuestion** again — the feature that shows you options to choose from.

Two rounds of quick questions.

ACTION: Use AskUserQuestion in 2 blocks

**Block 1 — Scope and platform (2 questions):**

Question 1: Which view are we designing for the MVP?
- Active meeting view (mid-meeting state) — Recommended, this is where the key interactions happen
- Pre-meeting lobby view
- Post-meeting summary view

Question 2: Which device are we designing for?
- Desktop — NodRoom users are on desktop 95% of the time (Recommended)
- Mobile — The screen is designed for mobile

[Note: The choice determines which single screen the prompt generates. We don't design both versions — that comes after the MVP.]

**Block 2 — Visual direction (4 questions):**

Question 3: What visual style fits NodRoom best?
- Minimal and clean — Generous whitespace, focused
- Modern and bold — Confident, striking
- Professional and sleek — Polished, trustworthy
- Warm and human — Friendly, approachable

Question 4: What typography style do you prefer?
- Sans-serif modern (Inter, Geist) — Clean and neutral
- Sans-serif geometric (Poppins, Outfit) — Modern and friendly
- Sans-serif humanist (Open Sans, Source Sans) — Warm and readable
- I have one in mind (specify)

Question 5: Which colour family do you prefer?
- Deep blues — Trust, professionalism
- Dark purples — Modern, premium
- Neutral elegance — Sophisticated, timeless
- Suggest a custom palette

Question 6: Do you have any website or app as a visual reference?
- No, I trust your judgement
- Clean component library style (shadcn/ui, Radix) — Accessible, functional, well-structured
- Yes, I have a reference (specify URL)

[Wait for user responses]

---

## [After receiving all responses]

Good. I've got everything I need to create the design prompt.

This prompt will compile:
- The product context
- User insights
- Competitive positioning
- All the preferences you've just chosen
- Technical requirements for html.to.design

**Note:** This analysis is more complex than the previous ones — it combines multiple documents and generates a detailed brief. Might take a bit longer than usual.

Here's the prompt:

```
Generate the design prompt using the template materials/Template_Design_Prompt.md. Incorporate the context from PRODUCT.md, the insights from interview-synthesis.md, the positioning from competitive-analysis.md, and the preferences I just chose. Save it to NodRoom/outputs/design-prompt.md
```

STOP: Enter the prompt or tell me to run it.

USER: Generate the design prompt using the template materials/Template_Design_Prompt.md. Incorporate the context from PRODUCT.md, the insights from interview-synthesis.md, the positioning from competitive-analysis.md, and the preferences I just chose. Save it to NodRoom/outputs/design-prompt.md

---

ACTION: Generate the design prompt using the template `materials/Template_Design_Prompt.md`, incorporating:
- Product context (from company-context/PRODUCT.md)
- Business objective: Q3 OKR from COMPANY.md — the design should be grounded in measurable outcomes (NPS from -8 to +20, action item follow-through from 23% to 50%)
- User insights (from outputs/interview-synthesis.md)
- Competitive positioning (from outputs/competitive-analysis.md)
- User's chosen preferences
- Technical requirements for html.to.design (from the template)
- **Typography:** Use the student's choice (Question 4), regardless of whether they modified the template. If the template still has Inter hardcoded, apply the student's choice in the final prompt.
- **Device:** Generate the prompt only for the chosen device (Question 2) — one screen, not two.

Save to `NodRoom/outputs/design-prompt.md`

[After creating the file]

---

## The design prompt

File created.

Look at what you've got: a **professional design briefing** that includes business context, research insights, art direction, and technical specifications — all in a single document, generated in minutes.

This is exactly the kind of deliverable that normally takes hours of manual work. You directed the entire process: chose the preferences, reviewed the template, gave the instructions. The AI did the heavy lifting.

STOP: Want to review the document?

USER: Yes / Show me / Let's see

---

## [If they want to review]

ACTION: Tell the student to open `NodRoom/outputs/design-prompt.md` from the side explorer or by `Cmd + click` (Mac) / `Ctrl + click` (Windows) on the path. Wait for them to confirm they have it open.

Remember: right-click the tab → **Open Preview** for the formatted view.

The document has these sections:
1. **Project Context** — What NodRoom is and why it exists
2. **Target User** — Based on the interview synthesis
3. **MVP Scope** — Only the active meeting view
4. **Art Direction** — Style, colours, typography, references
5. **Technical Requirements** — Specifications for html.to.design

Anything you'd like to adjust?

STOP: [Wait for response]

USER: No / Looks good / Perfect

## [If they don't want to review]

It's saved at `outputs/design-prompt.md` whenever you need it.

---

## Sprint 1 wrap-up

You've completed Sprint 1.

Think about what you've just done: in a series of sprints you've synthesised user interviews, analysed the competition, and created a professional design briefing — all directed by you, executed with AI.

**What you've produced:**

| File | Content |
|------|---------|
| `outputs/interview-synthesis.md` | Research synthesis with user insights |
| `outputs/competitive-analysis.md` | Market comparison matrix |
| `outputs/design-prompt.md` | Professional design brief ready to use |

**What you've learned:**

| Concept | What it's for |
|---------|--------------|
| IDE vs. web chat | Cursor + terminal let you manage files directly |
| Reference with `@` | Quick file access from the chat |
| Web analysis | Claude can extract info from public pages |
| Sub-agents | Parallel tasks to optimise time and resources |
| AskUserQuestion | Respond with structured options |
| Reusable templates | The ones in `materials/` work for your own projects |
| Specific prompts | Specifying paths and actions gives better results |
| Markdown preview | View formatted documents in Cursor |

**Philosophy reinforced:**
- MVP minimum: only the active meeting view
- Validate fast before expanding scope
- You direct, AI executes

STOP: Ready for Sprint 2?

USER: Yes / Let's go / Next

---

## Next steps: Sprint 2

In Sprint 2 we'll use this prompt to generate real visual proposals.

Here's how it'll work:
1. We'll generate **3 HTML options** with different visual styles
2. Each option will be a different interpretation of the brief
3. You can choose one, mix elements from several, or iterate
4. The HTML will meet specific technical requirements:
   - **Pixel perfect** — Precise alignment
   - **Chosen device** — Desktop (1440px) or mobile (390px)
   - **Base-8** — Consistent spacing system
   - **Light + Dark mode** — Both modes from the start
   - **Accessibility** — WCAG 2.1 AA + EN 301 549
   - **Tokenised CSS variables** — Ready to scale

5. We'll use **html.to.design** to convert the chosen HTML to Figma
6. We'll configure the plugin to import with **Figma variables and styles**: colours, spacing, typography
7. The plugin will import with **auto-layout and variables already applied**

---

Take a break if you need one. When you're ready, Sprint 2 is where things get visual.

**Reminder:** If you close Cursor, to pick up where you left off type `claude --continue` in the terminal. You can also type `claude` and then `/sprint-2-1` to go straight to Sprint 2.

STOP: Type `/sprint-2-1` to start Sprint 2: Design.

USER: /sprint-2-1

---

## Notes for Claude (Do not show to the student)

### About the template review
- If the user wants to modify the typography, make it an editable placeholder
- If they don't want to modify, nudge once — it's good practice for template reuse
- If they still decline, respect it. The typography they choose in the design questions will apply when generating the final prompt
- **Manual changes:** If the user edits the template by hand, remind them to save before asking for changes. If a conflict happens, guide them with the comparison view (see "Unsaved Changes and Conflicts" in instructor CLAUDE.md)

### About design preferences
- Recommended view is "active meeting view" because that's where the key interactions happen
- Desktop is recommended (95% of NodRoom users are on desktop), but mobile is valid if they prefer
- The device choice determines which single screen gets generated — we don't design both in the MVP
- For meeting tools, "minimal and clean" or "professional and sleek" tend to work well
- If the user chooses shadcn/ui / Radix as reference, use it as a **visual style inspiration** in the Art Direction section (clean, accessible, well-structured components) — not as a technical dependency. The generated HTML must remain plain HTML/CSS, never React or JSX.
- If the user has a custom web reference, incorporate it in the prompt

### About the design prompt
- Make sure to include ALL technical requirements for html.to.design:
  - Pixel perfect
  - Responsive (mobile-first or per choice)
  - Base-8 spacing
  - Light + Dark mode
  - WCAG 2.1 AA + EN 301 549
  - Tokenised CSS variables
  - Semantic HTML
- These requirements are critical for clean Figma import

### About html.to.design and components
- With recommended settings (activated in Sprint 2.1), the plugin imports: auto-layout, variables and local styles, HTML layer names, hover components, and hyperlinks
- What it does NOT import: a complete Design System (master components, variants beyond hover, documentation)
- If the user asks about Design System, explain it's a post-MVP step

### About the closing
- Good moment to recommend a break
- Sprint 2 is more visual and hands-on
- If the user has pending questions, resolve them before closing

## Success Criteria

- [ ] Student has reviewed insights from previous sprints
- [ ] Student had opportunity to review/modify the template
- [ ] Student chose design preferences (view, device, style, typography, colours, references)
- [ ] `outputs/design-prompt.md` created with the complete brief
- [ ] Student understands the next steps (3 HTMLs → html.to.design → Figma)
- [ ] Student knows the plugin imports auto-layout and variables
- [ ] Student knows how to resume the course if they close Cursor
