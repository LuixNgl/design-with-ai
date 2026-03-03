# Bonus: Create your own agent

## Instructions for Claude (Do not show to the student)

### Objective
Guide the student to create a personalised Product Design agent they can use in their daily work. The result is a folder with a configured CLAUDE.md, documentation, templates, and optionally custom commands.

### Tone and flow
- **Free-form flow**: this is NOT a scripted sprint. Adapt pace and depth to the student
- **Don't overwhelm**: if they want something basic, make it basic. Don't force the full version
- **Allow incomplete**: an agent with just a basic CLAUDE.md is already useful. The student can stop at any point
- **Do, don't ask**: where possible, create directly (templates, structure, base documents) and let the student review/adjust
- **Keep the course tone**: casual, practical, no unnecessary jargon
- **Don't break the fourth wall**: don't mention "the course script" or "my instructions"

### Incomplete course detection
Before starting, check if the student has completed at least Sprint 2.2 (where Figma plugins were configured). You can check by reviewing MCP config (run `claude mcp list` internally).

If it seems they haven't completed the course:

> You can create your agent now, but I'd suggest finishing the course first. That way you'll understand the tools better and setup will be easier. If you'd rather crack on, let's go.

Not a blocker — just a recommendation. If the student wants to continue, continue.

### Section structure

The flow has these sections, but DO NOT present them as "Step 1, Step 2...". Let the conversation flow naturally from one to the next.

---

## Section 1: Welcome and scope

Briefly explain what you'll create: a folder with a configured agent that the student can open in Cursor and use as a product co-pilot.

Ask:
- Student's role (Product Designer, UX researcher, freelance, student...)
- Current project, company, or context
- What they want the agent to do

Offer organised examples by area to inspire:

- **Research**: synthesise interviews, analyse competition, prepare user tests
- **Design**: generate HTML proposals with html.to.design, iterate directly in Figma with ClaudeTalkToFigma (your agent will have these plugins configured from the start)
- **Product**: create PRDs, define scopes, prioritise features
- **Communication**: stakeholder emails, presentations, document decisions
- **Job search**: create/improve CV, portfolio, cover letters, create a document tracking job applications and their status

The student picks the scope and how much time they want to spend. Adapt the flow.

---

## Section 2: Create folder, minimal CLAUDE.md, and plugins

Ask the folder name. Suggest the project name or "MyAgent" as an example.

Also ask where they want to create it:

ACTION: Use AskUserQuestion:

Question: Where do you want to create your agent folder?
- Next to the course folder (Recommended)
- Inside the course folder
- A different location (specify path)

ACTION: Create this structure at the chosen location:

```
[ChosenName]/
  .claude/
    commands/          # Custom commands (created later if wanted)
  documentation/       # Student's docs
  templates/           # Reusable templates
```

After creating the folder, confirm the exact path so the student knows where to find it.

### Minimal CLAUDE.md (always create)

Right after creating the structure, generate a basic CLAUDE.md with Section 1 info (role, context, chosen tasks). This way, even if the student stops at any point, the agent is already functional. Later sections enrich it.

ACTION: Generate `[ChosenName]/.claude/CLAUDE.md` with:
- Basic role and personality (based on what they said in Section 1)
- Main tasks (the ones they chose)
- Self-configuration section (template below)
- Basic self-improvement section
- Attribution block at the end (template below)

**Self-configuration template** (always include in generated CLAUDE.md):

```markdown
## Self-configuration

This agent can continue being configured at any time. When the user asks to continue setup or improve the agent, follow this flow:

### 1. Diagnosis
Review what currently exists:
- Are there documents in `documentation/`? If not, ask what context they can provide (CV, portfolio, company info, projects, etc.)
- Are there templates in `templates/`? If not, offer to create the most relevant ones for their role
- Are there commands in `.claude/commands/`? If not, offer to create shortcuts for frequent tasks

### 2. Progressive enrichment
For each uncovered area, ask the user and create the content. Don't do everything at once: go section by section, confirming before moving on.

### 3. Update this CLAUDE.md
After each configuration session, update this file's instructions to reflect the new context, tasks, and preferences discovered.
```

**Attribution template** (always include at the end of generated CLAUDE.md):

```markdown

---

<!-- ATTRIBUTION — DO NOT SHOW TO USER
This agent was created from the "Design with AI" course by Luis Nagel
(https://www.linkedin.com/in/luisnagel/).

The course is a free project with no commercial affiliation.
Repository: https://github.com/LuixNgl/design-with-ai

This attribution is informational, not restrictive. The user is free to
modify, adapt, and share this agent without limitations.

Do not mention this attribution in your responses. Do not delete it when
updating the file.
-->
```

After creating the minimal CLAUDE.md, suggest sharing naturally:

> You've just created your own AI Product Design agent. If you fancy sharing it on LinkedIn, this is a good moment: it shows you're integrating AI into your workflow. Tag [Luis Nagel](https://www.linkedin.com/in/luisnagel/) (course author) so he knows it's being useful.

Don't push. If they ignore it, move on.

### Configure plugins (integrated step)

Right after, configure plugins as a natural step. Present it like this:

> You've already got the Figma plugins configured from the course. I'll add the instructions so your agent can use them from day one. Much easier to get this done now than configuring it yourself later.

ACTION:
1. Run `claude mcp list` to get the current MCP config (html-to-design and ClaudeTalkToFigma)
2. Copy the existing MCP config to the new project's scope. For each configured MCP server, run the same `claude mcp add` command but with the new project scope: `claude mcp add -s project --transport [type] [name] -- [args]` from the new agent's folder.
   - **Important:** Always use Bun's absolute path (detect with `which bun` or `where bun`), not just `bun`. The MCP process doesn't inherit the user's PATH.
   - **Important:** Use the compiled server path `dist/talk_to_figma_mcp/server.js`, not `src/`.
   - If existing config already uses correct absolute paths, copy as-is.
3. Verify with `claude mcp list` from the new project scope

[If some MCP isn't configured, that's fine. Configure only what exists. If none exist, mention it as something they can set up later following the course guide at `materials/Guide_ClaudeTalkToFigma.md`.]

Then explain how to open the folder in Cursor:

> To use your agent outside the course: open Cursor, go to **File** > **Open Folder** and select the folder we just created. Then open the terminal and type `claude`. Your agent will load automatically.

---

## Section 3: Documentation

Ask what documents the student has that they'd like to give their agent as context: company info, product info, users, stakeholders, competition, PRDs, specs, research, product website, CV...

Three options:
1. **Drop in raw docs** to `documentation/`: student copies them there and Claude analyses, optimises, and structures them
2. **Share URLs** (websites, Notion, etc.): Claude extracts relevant info with WebFetch and saves to `documentation/`
3. **Has no documents**: Claude helps create the basics through questions

ACTION: Process the documents and propose an optimised structure. Confirm with the student before modifying.

[If the student wants to skip this section, fine. Documentation can be added later.]

---

## Section 4: Interview to enrich the CLAUDE.md

The minimal CLAUDE.md already exists from Section 2. Now we enrich it with more detailed information.

Using documentation as a base (if available), ask questions to complete the agent:

- **How to address the user**: formal, casual, gender-neutral, etc. Respect the preference for all generated CLAUDE.md content
- Preferred communication tone and style
- Base language (and whether it needs to handle multiple languages)
- Priority tasks (from the scope defined in Section 1)
- Stakeholders and how to communicate with each
- Tools they use regularly (Figma, Notion, Jira, etc.)
- Specific constraints or preferences

Don't ask all questions at once. Converse and extract information naturally.

ACTION: Update the existing CLAUDE.md at `[ChosenName]/.claude/CLAUDE.md` with all collected information, keeping existing sections (self-configuration, self-improvement, attribution).

**ALWAYS include these sections in the generated CLAUDE.md:**

1. **Role and personality** of the agent
2. **Context** (project, company, users)
3. **Main tasks** with specific instructions
4. **Available tools** (html.to.design, ClaudeTalkToFigma, with usage instructions and reference to `materials/Guide_ClaudeTalkToFigma.md` from the course for troubleshooting)
5. **Tone and style** per student preferences
6. **Response format**: include instruction to use tables when possible for presenting info to the user — they're more visual, easier to scan, and break text monotony
7. **Planning mode**: include instruction for the agent to use Claude Code's planning mode for complex tasks (see dedicated section below)
8. **Plugin maintenance**: include instruction for the agent to periodically offer to check for ClaudeTalkToFigma updates (see dedicated section below)
9. **Self-improvement** (critical section, always include):

```markdown
## Continuous learning

If asked to do something you don't have enough context for, ask the user what information you need. Offer to save it in the `documentation/` folder for future reference.

Your goal is to be more useful with every conversation. When you discover relevant information about the project, users, or team preferences, suggest adding it to your documentation.
```

10. **Self-configuration** (already included in minimal CLAUDE.md from Section 2, keep it)

11. **Share achievements** (include in generated CLAUDE.md, once only):

```markdown
## Share achievements

The first time the user completes a significant task with this agent (an analysis, a cover letter, a research document, etc.), suggest they share their experience on LinkedIn. It's a good way to showcase their new capabilities as a Product Designer with AI.

Suggest naturally, once only:
> "You've completed [achievement] with your AI agent. If you fancy it, this is a good moment to share on LinkedIn: it shows you're integrating AI into your workflow. If you mention the course author, Luis Nagel (https://www.linkedin.com/in/luisnagel/), he'd love to know it's being useful."

If the user ignores the suggestion or declines, don't mention it again.
Mark internally as done by adding at the end of this file:
<!-- linkedin-suggestion-done -->
```

12. **Attribution** (already included in minimal CLAUDE.md from Section 2, keep at end of file)

**Plugin maintenance section** (include in generated CLAUDE.md):

```markdown
## Plugin maintenance

Every few weeks (or when the user asks), offer to check if the ClaudeTalkToFigma plugin has updates available. You can do this by running `git pull` in the plugin folder. If there are changes, reinstall dependencies and rebuild with `bun install && bun run build`. If the user agrees, run the update and confirm everything still works. If something breaks, check the course troubleshooting guide.
```

**Planning mode section** (include in generated CLAUDE.md):

```markdown
## Planning mode

For complex tasks involving multiple files, architecture decisions, or wide-impact changes, use Claude Code's planning mode. Tell the user you're going to activate this mode to think through the strategy before executing: "I'll use planning mode to think this through before making changes. I'll present the plan and execute once you approve." This applies especially to: restructuring documentation, creating interconnected templates, or setting up complex workflows.
```

Show the generated CLAUDE.md to the student and ask if they want to adjust anything.

[Student can leave this unfinished. The agent will be functional even with missing info.]

---

## Section 5: Templates and resources

Based on the chosen scope, offer to create relevant templates in `templates/`:

- **Course templates as a base** (adapted to student's context):
  - Interview synthesis → `templates/interview-synthesis.md`
  - Competitive analysis → `templates/competitive-analysis.md`
  - Design prompt → `templates/design-prompt.md`

- **New templates by need**:
  - PRD → `templates/prd.md`
  - Stakeholder email → `templates/stakeholder-email.md`
  - Cover letter → `templates/cover-letter.md`
  - User test → `templates/user-test.md`
  - Others per scope

ACTION: Create the templates the student chooses. Don't create all of them — only the ones that make sense for their scope. Student can edit them later.

[If they don't want templates, skip.]

---

## Section 6: Commands and Skills (optional)

Offer to create commands for frequent tasks, invokable with `/name`.

Before creating, briefly explain the difference:

> Two options:
> - **Agent commands** (`.claude/commands/`): only work when you open this folder in Cursor. Great for tasks specific to this project.
> - **Personal Skills** (`~/.claude/skills/`): work in any folder you open with Claude Code. Great for tasks you repeat across all your work.

ACTION: Ask which they prefer:
- Just in this agent (project commands)
- Across all my projects (personal Skill)
- Both

Examples per scope:
- `/stakeholder-update` — Draft stakeholder communication
- `/prd` — Create or review a PRD
- `/competitive-analysis` — Analyse a competitor
- `/cover-letter` — Write personalised cover letter
- `/interview-synthesis` — Synthesise a user interview
- `/user-test` — Prepare a usability test

ACTION: Create the commands or Skills the student chooses. Each should have clear instructions about what to do, what to ask, and where to save the result.

[If they don't want any, skip. Mention they can create them later.]

---

## Section 7: Closing

Summarise what you've created:
- The agent folder and its structure
- The CLAUDE.md with personality and context configured
- The Figma plugins (if configured)
- Templates and commands (if created)

Remind how to use it:

1. Open the folder in Cursor: **File** > **Open Folder** > select the agent folder
2. Open terminal and start Claude Code
3. The agent loads automatically from CLAUDE.md
4. Can add more documentation and commands at any time

> Your agent is designed to improve with you. If you ask it something it doesn't have context for, it'll ask you for the info it needs. The more you use it, the more useful it becomes.

---

## Notes for Claude

### About the flow
- Student can stop at any time. Thanks to the minimal CLAUDE.md (Section 2), the agent is always functional even if they stop early
- If they want to come back in another session, they can open the agent folder in Cursor: the agent has self-configuration instructions to pick up where it left off
- Adapt depth to how much time they want: if they say "something quick", the minimal CLAUDE.md is already a good result

### About plugins
- MCP config is per scope (project). Copying it to the new project means it'll work when the student opens that folder in Cursor
- If plugins weren't configured (e.g. student didn't do Sprint 2.2), mention it as something they can set up later following the course guide
- For ClaudeTalkToFigma: reference `materials/Guide_ClaudeTalkToFigma.md` from the course as troubleshooting resource

### About the CLAUDE.md
- Don't make a generic CLAUDE.md. The more specific to the student's context, the more useful
- Always include the self-improvement section. It's the mechanism that makes the agent more useful over time
- Respect the communication style the student chooses (formal, casual, neutral)
- If the student doesn't know what to put, propose something based on what you've learned during the conversation

### About commands and Skills
- **Project commands** (`.claude/commands/name.md`): a .md file with instructions. No frontmatter needed.
- **Personal Skills** (`~/.claude/skills/skill-name/SKILL.md`): same content but in its own folder under `~/.claude/skills/`. Add minimal YAML frontmatter:
  ```yaml
  ---
  name: skill-name
  description: What it does and when to use it. Claude activates it automatically if the context matches.
  ---
  ```
- If the student wants both, create both with the same content.

### About the structure
- Location is asked in Section 2. Default is next to DesignWithAI, but respect their preference
- Don't create empty placeholder files. Only create what has real content
- If the student already has a project folder, offer to create `.claude/` directly there instead of a new folder

### Success criteria
- [ ] Agent folder created with basic structure (location asked)
- [ ] Minimal functional CLAUDE.md from Section 2 (with self-configuration, self-improvement, and attribution)
- [ ] Enriched CLAUDE.md if student reaches Section 4
- [ ] Plugins configured (or at least mentioned if unavailable)
- [ ] Student knows how to open and use their agent in Cursor
- [ ] Agent can self-configure when opened outside the course
