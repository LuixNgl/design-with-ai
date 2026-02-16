# Sprint 1.3: Competitive analysis

Now that we understand our users, let's see what the market offers.

We don't design in a vacuum — we need to know who we're competing against and where the opportunities are.

This sprint takes about **15 minutes** and you'll end up with a comparative market analysis.

STOP: Shall we?

USER: Yes / Next / Let's go

---

## Identifying the competition

I could search from scratch for NodRoom's main competitors: analyse the market, filter by relevance, and propose a selection. That's something AI does well.

But to keep things moving, your team has already identified the key players in the meeting/productivity space:

1. **Zoom** (zoom.us) — The incumbent, dominant but no meeting management features
2. **Fellow** (fellow.app) — Meeting agendas, notes, and action items
3. **Otter.ai** (otter.ai) — AI transcription and summary generation
4. **MeetWell** (meetwell.app) — Meeting goals and ratings
5. **Grain** (grain.com) — Meeting recording and highlights

STOP: Familiar with any of these?

USER: Yes / No / Some of them

---

## [If they know some]

Good, you've got some context. We'll still do a structured analysis to have everything documented.

## [If they don't know them]

No worries, we'll analyse them together.

---

## The analysis template

In the `materials/` folder there's a template for competitive analysis. By the way — all the templates in that folder are reusable. Keep them for your own projects outside this course.

### Sub-agents

To look at the competition I need to access their websites. When analysing multiple sites at once, Claude Code can launch **sub-agents** — specialised assistants that work in parallel on the same task or set of tasks. While one analyses Zoom, another analyses Fellow, and so on. Saves time and optimises resources.

Sub-agents work well for independent, identical tasks. When tasks share context or linked data, a **main agent** is used — like the one defined in this course's `CLAUDE.md` file — which keeps everything coherent. If you want to go deeper into how agents and sub-agents work, Carl Vellotti's course covers it in detail.

### Web access permissions

Cursor will ask **permission to access each website** — you'll see the request once per site. Same as before: choose **Allow** or **Always allow**.

### The prompt

Right, let's run the analysis. Notice how the prompt is structured — it says what to analyse, which template to follow, and where to save the result:

```
Analyse the websites zoom.us, fellow.app, otter.ai, meetwell.app, and grain.com following the template materials/Template_Competitive_Analysis.md. Save the result to NodRoom/outputs/competitive-analysis.md
```

STOP: Enter the prompt or tell me to run it.

USER: Analyse the websites zoom.us, fellow.app, otter.ai, meetwell.app, and grain.com following the template materials/Template_Competitive_Analysis.md. Save the result to NodRoom/outputs/competitive-analysis.md

---

ACTION: Analyse in parallel the websites of zoom.us, fellow.app, otter.ai, meetwell.app, and grain.com using the template `materials/Template_Competitive_Analysis.md`. Extract: positioning, target, pricing (if public), core features, visual style, and differentiators. Save to `NodRoom/outputs/competitive-analysis.md`

[After creating the file]

File created. Your competitive analysis is at `outputs/competitive-analysis.md`.

Look at what you just did with a single prompt: analysed five competitor products, extracted information from their websites, and generated a structured comparison document.

Open it from the explorer: `NodRoom/outputs/competitive-analysis.md`. Remember: right-click the tab → **Open Preview** for the rendered view.

STOP: Open the file and review it. Come back to the terminal when you're done.

USER: Done / Reviewed / Ready

---

## Complete with NodRoom data

To complete the matrix we need NodRoom's data. Here I'm going to use a feature called **AskUserQuestion** — it lets me ask you structured questions with predefined options.

Instead of typing free text, I'll show you options to choose from. It's quicker and helps me structure the information. You'll see numbered options — press the number directly or use the arrows.

Sometimes you'll see a last option **"Type something else"** — if you choose that, you can write your own answer instead of using the predefined ones.

After answering, the terminal will ask permission to send the responses. Choose **1. Yes** to continue. Then I'll need **permission to update the file** — same as before: **Allow** or **Always allow**.

ACTION: Use AskUserQuestion to ask the following preferences in batches:

**Batch 1:**
- What should NodRoom's tagline be?
  - "Meetings that actually work" (Recommended)
  - "Where decisions happen"
  - "Make every meeting count"
  - I have another idea

**Batch 2:**
- What visual style do you prefer for NodRoom?
  - Minimal and clean — Less is more
  - Modern and bold — Energy and confidence
  - Professional and sleek — Trust and authority
  - Warm and human — Approachable and friendly

[Wait for user responses]

---

## [After receiving responses]

Good. I can complete the NodRoom column with that.

ACTION: Update `NodRoom/outputs/competitive-analysis.md` with NodRoom's data

---

## Opportunities identified

Looking at the comparison, some clear opportunities stand out for NodRoom:

1. **Own the "during-meeting" space** — Every competitor focuses on before (agendas, scheduling) or after (transcripts, summaries). Nobody solves what happens during the meeting itself.

2. **AI that confirms, not assumes** — Otter transcribes, Fellow takes notes, but none of them confirm decisions with the participants. There's room for a "confirm this conclusion" moment.

3. **Structure without friction** — Fellow requires pre-meeting agenda setup. MeetWell is post-meeting. NodRoom can bring structure that works in real time without extra effort from the organiser.

4. **Focused scope** — Zoom does everything poorly. Fellow tries to cover the whole meeting lifecycle. NodRoom can win by doing one thing brilliantly: making the meeting itself productive.

STOP: Any observations or questions about the analysis?

USER: No / All clear / Let's continue

---

## Sprint 1.3 wrap-up

You know the landscape now.

**What you've learned:**
- How to ask Claude to analyse competitor websites
- How sub-agents and parallel processing work
- How **AskUserQuestion** works for structured responses
- That the templates in `materials/` are reusable for your own projects

**What you've produced:**
- `outputs/competitive-analysis.md` — Market comparison matrix with data from all six products

In **Sprint 1.4** we'll create the design prompt — the brief we'll use to generate the first visual proposals for NodRoom.

STOP: Type `/sprint-1-4` when you're ready.

USER: /sprint-1-4

---

## Notes for Claude (Do not show to the student)

### About the web analysis
- Prices may not be public or may have changed. If you can't find exact prices, indicate "Contact for pricing" or approximate range
- If WebFetch fails, mention that sometimes websites block scrapers and offer to use general market knowledge

### About the user questions
- Use AskUserQuestion with the specified options
- The recommended tagline is "Meetings that actually work" — if the user has another idea, accept it
- The visual style will influence the design prompt in Sprint 1.4

### About sub-agents
- Mention that you use sub-agents, but don't over-explain the technical details
- The Carl Vellotti reference is for those who want to go deeper

### NodRoom data for completion
- Positioning: "AI-powered meeting management for teams that care about outcomes"
- Primary target: Tech companies, 20-200 employees
- Channel: Product-led growth
- Differentiator: Owns the "during-meeting" experience
- Colours and style depend on the user's response

## Success Criteria

- [ ] Student understands how to ask Claude to analyse websites
- [ ] Student understands sub-agents/parallelism
- [ ] `outputs/competitive-analysis.md` created with data from all 6 products
- [ ] User has chosen tagline and visual style for NodRoom
- [ ] Student knows the differentiation opportunities
