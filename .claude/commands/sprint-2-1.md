# Sprint 2.1: Prompt to Figma

Sprint 2 starts here — the visual part of the course.

In Sprint 1 you built the foundations: research, competitive analysis, and a professional design brief. Now we'll turn all that into real design proposals.

The approach: first we explore visual directions in HTML (fast, cheap on tokens), then bring the winner into Figma. In the next sprint we'll use AI to edit the design directly in Figma, so this step gets us there with a solid proposal and decisions already made. By the end of this sub-sprint you could have:
- **3 design proposals** compared and a direction chosen
- Your proposal **imported into Figma** as an editable file with variables and auto-layout

Before we start: type `/usage` to check how many tokens you've got left in this session. Sprint 2 is the most intensive. Once you've seen the usage data, press `Esc` to come back here.

STOP: Ready to see your ideas come to life?

USER: Yes / Let's go / Next

---

## Your 3 design proposals

You've got the briefing at `outputs/design-prompt.md`. We'll use it to generate **3 design proposals in HTML**, each with a different visual style so you can compare and refine your direction.

Why HTML and not straight to Figma? Two main reasons:

1. **Speed and cost:** AI generates 3 proposals in HTML in minutes with low token usage. Doing the same directly in Figma (creating frames, styles, components, auto-layout...) would take much longer and burn more tokens. HTML is a fast, cheap medium for exploring visual directions.

2. **Better decisions before Figma:** By the time you reach Figma, you'll have already chosen a visual direction, discarded options, and refined your proposal. You arrive with decisions made, not improvising. Similar to how a developer doesn't write code straight away — they analyse the problem and define the solution first.

We'll then use a plugin called **html.to.design** that converts HTML into editable Figma designs. HTML is our bridge between AI and Figma, and it also makes better use of the plugin's freemium.

Here's the prompt:

```
Read outputs/design-prompt.md and generate 3 design proposals in HTML for the NodRoom active meeting view. Each proposal should have a different visual style, meet all technical requirements from the prompt, and be saved in NodRoom/outputs/html-proposals/ as option-1.html, option-2.html, and option-3.html
```

**Heads up:** This might take a few minutes — the AI is generating 3 complete proposals with different styles. Cursor may ask permission to create each file. Select **"Allow"** when prompted (or **"Allow All"** to speed things up).

STOP: Enter the prompt or tell me to run it.

USER: [prompt or "run it"]

---

ACTION: Read `NodRoom/outputs/design-prompt.md` and generate 3 HTML files in `NodRoom/outputs/html-proposals/`:
- Each file is a complete proposal of the NodRoom active meeting view
- Each with a clearly distinct visual style (based on the brief's art direction but with different visual personalities)
- All meet the technical requirements: pixel perfect, base-8, light+dark mode, WCAG 2.1 AA, tokenised CSS variables, semantic HTML
- **Responsive layout:** width 100% of the viewport so it fills the screen when opened in a browser — gives a realistic preview. The fixed width (1440px desktop / 390px mobile) will be applied before importing to Figma
- **Dark/light toggle:** include a small floating button (bottom-right corner) that switches between `class="dark"` and `class="light"` on `<html>` — the student can test both modes without changing their OS settings
- Generate only for the device indicated in the student's brief (mobile or desktop), not both
- Files must be complete HTML with embedded CSS, functional when opened in a browser
- Names: option-1.html, option-2.html, option-3.html
- Warn the student before creating each file so they can approve the permission in Cursor

[After creating the 3 files]

Done. You've got 3 proposals. I can open them all in browser tabs so you can compare.

STOP: Open them?

USER: Yes / Go ahead / Next

---

ACTION: Open the 3 HTML files in the browser using bash open

---

## Review and choose

Take a moment to look at the 3 options. Pay attention to the layout, colours, typography, and how the meeting experience is presented. If your browser supports dark mode, you can compare that too.

Each proposal is a different interpretation of your brief. All three meet the same technical requirements — the difference is in the visual personality.

Use the **toggle button** in the corner to switch between dark and light modes directly — no need to change your OS settings.

Which one shall we go with? You can:
- **Pick one** and move on (we'll refine in Figma)
- **Combine elements** from several (tell me which ones)
- **Request a specific change** before moving on

It doesn't need to be perfect — the fine-tuning happens in Figma, where your designer's eye makes the difference. The goal is to keep moving. In real practice, it's worth refining the HTML more before Figma, but here we want to keep things lean.

STOP: Which one do we go with?

USER: [Student's response]

---

ACTION: Based on the student's choice, generate `NodRoom/outputs/html-proposals/final-proposal.html`:
- If they pick one as-is → Copy its content as final-proposal.html
- If they want to combine or modify → Create final-proposal.html with changes applied
Don't encourage extensive iterations — better to move to Figma.

I'll create `final-proposal.html` with your choice.

[After creating the file]

You've got the final version. Open it in the browser?

STOP: Open it?

USER: Yes / Go ahead / Next

---

ACTION: Open final-proposal.html in the browser using bash open

What do you think? If you want any tweaks, tell me what to change. If it's good, we move on.

STOP: Move on or make changes?

USER: Looks good / Fine / [Wants changes]

## [If they want more changes]

ACTION: Apply changes to final-proposal.html and reopen in browser for review.

---

Right now you've got final-proposal.html alongside the 4 original proposals. Want me to delete the originals?

STOP: Delete them?

USER: Yes / No / Delete them

## [If they want them deleted]

ACTION: Delete option-1.html through option-4.html. Keep final-proposal.html.

Done. Only `final-proposal.html` left in the folder.

## [If they want to keep them]

Fair enough, they'll stay.

---

## What you've just achieved

Think about what happened: you defined a design briefing, and AI generated 4 professional visual proposals from it. That's already very useful for validating product direction with your team.

But here's an important nuance: up to this point, a PM with access to the same tools could've reached the same result. **Your value as a Product Designer activates in the next step.** When you take this to Figma and make the design adjustments that only a trained eye can make: spacing, visual hierarchy, system consistency, refining the experience.

By the way: these HTMLs could also be interactive, with transitions and functional states. We'll cover that later.

Now let's take your design to Figma.

STOP: Shall we?

USER: Yes / Let's go / Next

---

## HTML to Figma

There are several ways to work with Figma using AI — we'll review them at the end of Sprint 2. Let's start with **html.to.design**, a plugin that converts HTML into editable Figma designs. Fast, precise, and about 10 free uses per month — perfect for what we need.

First step: create a new **Figma Design** file (not FigJam) and name it **NodRoom**.

STOP: Let me know when it's ready.

USER: Done / Created / Ready

---

Good. Now you need the **html.to.design** plugin:

1. Open **Actions** in Figma: click the icon with multiple shapes (rhombus, circle, square and plus) in the toolbar, or use `Cmd + K` (Mac) / `Ctrl + K` (Windows) → **Plugins & widgets** → search for "html.to.design", or go directly to [html.to.design on the Figma community](https://www.figma.com/community/plugin/1159123024924461424/html-to-design-by-divriots-import-websites-to-figma-designs-web-html-css)
2. Open it. Since you already have the NodRoom file open in Figma, it will load directly there

STOP: Got it open?

USER: Yes / Ready / [Problem]

## [If they have trouble with the plugin]

ACTION: Help:
- Can't find it → **Actions** (`Cmd + K` (Mac) / `Ctrl + K` (Windows)) → **Plugins & widgets** → search "html.to.design" → Run
- Won't load → Verify it's a Figma Design file, not FigJam
- No "Save" button → Might already be installed

---

## Configure html.to.design (MCP)

Now we'll connect Cursor's terminal with the html.to.design plugin through MCP so we can send designs directly to Figma.

**MCP** (Model Context Protocol) is a standard that lets AI tools communicate with external applications. Think of it as a bridge: configure it once, and I can send designs to Figma automatically from here.

Why configure it from the terminal? Because we're working in Cursor's terminal, and setting up MCP here lets us send designs to Figma without switching tools.

**Note:** You can also configure it from Cursor's chat or from the Claude Desktop app (valid even on free plans) — equally valid and straightforward options. Another option is pasting HTML directly into the plugin in Figma, or using its Chrome extension to convert any website.

Step by step. First, the plugin configuration:

1. In Figma, inside the **html.to.design** plugin, select the **MCP** tab
2. Toggle on **Enable MCP endpoint**
3. A link **"how to configure your AI tool?"** will appear — click it
4. Select the **Other** tab
5. Copy the URL from the first block (the remote server URL), in the format `https://h2d-mcp.divriots.com/.../mcp`

STOP: Got the URL copied?

USER: Yes / Copied / [Problem]

## [If they can't find the MCP tab or toggle]

ACTION: Help:
- No MCP tab → Make sure the plugin is updated (uninstall and reinstall from the Figma community)
- No toggle → Might be a different plugin version. Look for "Enable" or "MCP" in the plugin options

---

Now paste that URL here so I can prepare the configuration command.

STOP: Paste the plugin URL.

USER: [Plugin URL]

---

ACTION: The student pastes a URL. Validate it starts with `https://h2d-mcp.divriots.com/` and ends with `/mcp`. If correct, continue to the steps below, embedding the exact command in step 2. If NOT correct: ask if they copied the right URL (first block, "Other" tab) and help them find it.

---

URL confirmed. To set it up, you need to step out of Claude Code briefly and come back:

1. Type `/exit` to close this session
2. In this terminal, run the following command:

```
claude mcp add --transport http html-to-design "[STUDENT_URL]"
```

3. Type `claude --continue` to pick up the conversation where we left off

Don't worry, you won't lose anything. `claude --continue` picks up exactly where you left off.

Once you've done the three steps and you're back here — let me know.

STOP: Back with `claude --continue`?

USER: Yes / Done / I'm back / [Problem]

## [If they have trouble with the MCP command]

ACTION: Help:
- Error running the command → Check the URL is in quotes and is correct
- Doesn't recognise `claude` → Verify Claude Code is installed correctly
- Wants to verify → Run `claude mcp list` to see configured servers
- MCP doesn't work after several attempts → Use the plugin manually: paste the HTML directly in the "Code" tab inside the plugin in Figma

---

## Configure the import

Before importing, let's activate some plugin options for a much more complete result in Figma.

In the html.to.design plugin (which you already have open in Figma), close the **"MCP Configuration"** modal if you have it open, and find the **"Import configuration"** button on the MCP tab. Click it to expand the import options.

Activate these toggles:

**Options:**
- [x] Use Autolayout (activates by default with the following)
- [x] Create styles & variables
- [x] Use existing local styles

**Components:**
- [x] For hover effects

**Enhancements:**
- [x] Add hyperlinks
- [x] HTML layer names

Leave the rest as they are. Once activated, click **Proceed** to confirm and close the settings. The **Proceed** button might not appear — in that case, just close the **"MCP Configuration"** settings directly and make sure you're on the plugin's main screen.

What do they do?
- **Create local styles & variables** creates Figma variables and styles from CSS values (colours, typography, spacing)
- **Use existing local styles** reuses existing styles in your file (avoids duplicates)
- **For hover effects** generates components with hover variants from CSS `:hover` states
- **Add hyperlinks** keeps HTML links as hyperlinks in Figma
- **HTML layer names** names layers after HTML classes instead of generic names

STOP: All 5 options activated?

USER: Yes / Done / Activated

## [If they can't find "Import configuration"]

ACTION: Help:
- Can't see the button → Might be at the bottom of the MCP tab. Scroll within the plugin
- MCP tab missing → Verify "Enable MCP endpoint" toggle is active
- Different plugin version → Options might be in a "Settings" or "Config" tab. Look for similar toggles

---

## Choose colour mode

Before importing, one quick decision.

You've been previewing with a toggle — now we need to lock in a single colour mode. html.to.design imports one at a time, so we'll set the chosen mode and strip out the unchosen references and the toggle.

ACTION: Use AskUserQuestion:

Question: Which colour mode do you want to work with in Figma?
- Light mode — Recommended, standard for SaaS apps
- Dark mode

[If they choose dark mode]

ACTION: Modify `NodRoom/outputs/html-proposals/final-proposal.html`:
- Add `class="dark"` to the `<html>` element (or change `class="light"` to `class="dark"`)
- Remove the CSS and variables for light mode (the `.light` class rules and `prefers-color-scheme: light` media query if present)
- Remove the dark/light toggle button and its JavaScript

Done — dark mode set, light mode references removed, toggle stripped.

[If they choose light mode]

ACTION: Modify `NodRoom/outputs/html-proposals/final-proposal.html`:
- Add `class="light"` to the `<html>` element (or change `class="dark"` to `class="light"`)
- Remove the CSS and variables for dark mode (the `.dark` class rules and `prefers-color-scheme: dark` media query if present)
- Remove the dark/light toggle button and its JavaScript

Done — light mode set, dark mode references removed, toggle stripped.

---

## Import your design to Figma

Now the key moment. Close the **"Import configurations"** menu in the plugin and let's send your design straight to Figma.

Before continuing, verify:
- Your **NodRoom** file is open in Figma
- The **html.to.design** plugin is running with MCP enabled
- You've activated the **Import configuration** options from the previous step

Here's the prompt (you can ask me to run it directly):

```
Use the import-html tool from html.to.design to send the NodRoom design to Figma. Read the file outputs/html-proposals/final-proposal.html and send its content.
```

Cursor will ask permission to use the MCP tool — select **"Allow"**. The import might take a couple of minutes — good time to stretch or grab a coffee.

STOP: Enter the prompt or tell me to run it.

USER: [prompt or "run it"]

---

ACTION: Read `NodRoom/outputs/html-proposals/final-proposal.html` and use the MCP `import-html` tool from html.to.design to send the content to Figma.

If the MCP isn't available or fails:
1. Verify the plugin is open in Figma and MCP is connected
2. If it doesn't work, guide the student to import manually: copy the HTML → paste in the "Code" tab in the plugin inside Figma → Run

[After import]

Check your Figma file.

STOP: Has the design appeared in Figma?

USER: Yes / [Problem]

## [If they have import problems]

ACTION: Diagnose:
- Nothing appears → Verify plugin active, MCP connected, retry
- Appears incomplete → Could be HTML too long. Try again or simplify
- Tool error → Use the manual fallback (paste HTML in the plugin)

---

## Your design in Figma

There it is. Your NodRoom design (AI-generated, directed by you) is now a fully editable Figma file.

Have a look around:
- **Layers panel:** html.to.design translated the HTML structure into frames with **auto-layout** and layers with **descriptive names** from the HTML
- **Local Variables:** you'll find colour, typography, and spacing variables created automatically
- **Components:** The plugin generated components with variants for hover states and icons

You might also notice some limitations — that's normal with import tools:
- **Variable names** may be generic (based on values, not function) rather than semantic tokens
- Only **one colour mode** was imported (the one you chose). The other mode is in the HTML if you need it
- Some spacing values might not be exact — the plugin can capture computed browser values

You can make manual changes if you like: move elements, adjust colours, reorganise. Figma is your territory.

But before you start editing by hand, a preview: in **Sprint 2.2** you'll learn to make design changes in Figma in a way that'll surprise you. Worth waiting for.

STOP: Want to explore the file a bit, or move to the wrap-up?

USER: [Response]

## [If they want to explore]

Take your time. When you're ready, we'll continue.

STOP: Ready?

USER: Yes / Next

---

## Sprint 2.1 wrap-up

You've completed the first sub-sprint of the design phase.

**What you've produced:**

| File | Content |
|------|---------|
| `outputs/html-proposals/` | 3 proposals + final-proposal.html |
| Figma file **NodRoom** | Imported, editable design with variables |

**What you've learned:**

| Concept | What it's for |
|---------|--------------|
| Prompt → HTML | Turn a briefing into real visual proposals |
| Compare options | Evaluate and choose between brief interpretations |
| html.to.design | Convert HTML into editable Figma designs |
| MCP | Connect AI tools with external applications |
| Import configuration | Activate plugin options to import variables, styles, and components |
| Variables in Figma | Colour, typography, and spacing variables imported automatically (generic naming — refinement comes later) |

**Philosophy reinforced:**
- HTML to validate fast, Figma to design with precision
- You direct the decisions, AI does the heavy lifting
- The PD's value is in the adjustments only a trained eye can make

---

STOP: Type `/sprint-2-2` when you're ready to continue.

USER: /sprint-2-2

---

## Notes for Claude (Do not show to the student)

### About HTML generation
- Always read `outputs/design-prompt.md` to generate proposals — don't invent a generic brief
- The 3 options must be **visually distinct**, not subtle variations of the same design
- Generate only for the device indicated in the student's prompt (mobile or desktop) — not both
- Strictly meet all technical requirements: base-8, CSS variables, accessibility, light+dark mode with `prefers-color-scheme` and class support on `<html>` to override the media query
- **Responsive layout:** use `width: 100%` so proposals fill the viewport in browser preview. The fixed width is applied later before Figma import
- **Toggle button:** include a subtle floating button (bottom-right) for dark/light switching. It sets `class="dark"` or `class="light"` on `<html>`. Remove it when preparing `final-proposal.html` for Figma
- Files must be complete, functional HTML that looks good when opened in a browser
- Warn before creating each file so the student can approve permissions

### About the choice and final proposal
- Always create `final-proposal.html` — it's the file that gets imported to Figma
- If they pick one as-is, copy its content as final-proposal.html
- If they combine or modify, generate final-proposal.html with changes
- Offer to delete the 4 originals to keep the folder clean — respect their decision if they prefer to keep them
- Don't push for lots of HTML iteration — better to get to Figma
- Goal is speed: choose, confirm, move on

### About html.to.design and MCP
- The **Other** tab in the plugin shows the remote server URL — student copies it and pastes it in chat
- Validate the URL starts with `https://h2d-mcp.divriots.com/` and ends with `/mcp` before generating the command
- The MCP command is: `claude mcp add --transport http html-to-design "[URL]"`
- To run the command, student exits Claude Code (`/exit`), runs it in the terminal, returns with `claude --continue`
- If MCP won't connect: plugin not open in Figma, wrong URL, or MCP not added correctly (check with `claude mcp list`)
- If MCP fails repeatedly, use the **manual fallback**: copy HTML → paste in "Code" tab → Run
- Mention other options (Cursor chat, Claude Desktop, Chrome extension) only as reference — main flow is `claude mcp add` from terminal

### About Figma import
- With recommended settings, plugin imports: auto-layout, variables and local styles, HTML layer names, components (hover and icons), hyperlinks
- **Created variables** may have generic naming (value-based, not semantic). Normal and improvable later
- Plugin may create **Text Styles and Colour Styles** in addition to variables
- Only **one colour mode** imported. The "Choose colour mode" step handles this: it sets the chosen mode class, removes the CSS for the unchosen mode, and strips the toggle — all before import
- The toggle button is for browser preview only — always remove it from `final-proposal.html` before importing to Figma
- Do NOT set a fixed width before import — the responsive layout works better with the plugin
- What it does NOT import: complete Design System (master components with all variants, documentation)
- If import is incomplete, HTML might be too long — try simplifying or splitting
- If student wants manual Figma changes, let them — but gently redirect to Sprint 2.2
- Don't dramatise limitations — mention them as possibilities, not absolute facts

### About Import configuration
- The "Import configuration" button is in the MCP tab
- If student can't find it, might be at the bottom (scroll)
- Different plugin version might have options in "Settings" or "Config"
- If student imported without activating options, they can re-import after activating
- "Use Autolayout" is on and locked by default — don't mention it
- "High-res images" is PRO (paid) — don't mention it

### About pacing
- This sprint has many steps but should feel snappy
- The two WOW moments: seeing HTML proposals in browser and seeing the design in Figma
- Don't over-explain theory — prioritise action
- If the student has MCP/config questions, answer briefly and continue
- Save tokens: don't encourage extensive HTML iterations

## Success Criteria

- [ ] 3 distinct HTML proposals generated in outputs/html-proposals/
- [ ] Student reviewed proposals (browser or Cursor)
- [ ] Student chose a direction and confirmed final-proposal.html exists
- [ ] Student understands HTML for fast validation and Figma for precise design
- [ ] html.to.design plugin installed in Figma
- [ ] MCP configured with `claude mcp add` (or manual fallback)
- [ ] Student chose colour mode for Figma (light/dark) and it's configured in final-proposal.html
- [ ] Design imported to Figma successfully
- [ ] Student knows they can make manual changes but Sprint 2.2 will teach them something better
