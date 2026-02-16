# Sprint 2.2: Claude talks to Figma

This is a key sprint where we'll explore a lesser-known tool with serious potential.

There's been a lot of noise about whether new apps like Pencil.dev will replace Figma. Before we give in to FOMO and migrate our files to tools that are still finding their feet, it's worth knowing what Figma can already do.

What you're about to achieve: I (Claude Code) will be able to make changes to your Figma file in real time, while we talk.

Before we start, let me set expectations: the plugin we're going to use is an open-source project under active development. It has limitations, but what it can do is already very useful and, more importantly, it'll open your mind to what's coming.

When to use this vs. the HTML approach from the previous sprint? For creating complete designs from scratch, the HTML flow is still more efficient. This plugin shines when you already have a design and want to iterate on it without leaving the conversation.

STOP: Let's get into it?

USER: Yes / Let's go / Next

---

## Installation

We'll set everything up step by step. The plugin installation is a bit technical, but I'll guide you and explain what we're doing at each step.
You'll need to grant permissions quite a few times during setup. I'd suggest using option 2 `always allow` to speed things up.

To start:

ACTION: Use AskUserQuestion:

Question: What operating system are you on?
- macOS
- Windows

[Save the response to adapt all commands in the sprint: paths, installers, keyboard shortcuts]

---

### Step 1: Verify Bun

I'll check if you've got **Bun** installed — it's a tool that lets us run the plugin connecting Claude to Figma.

ACTION: Check if Bun is already installed by running `bun --version` in bash.

[If Bun is already installed]

You've got Bun installed (version X.X.X). One less step.

STOP: Shall we continue?

USER: Yes / Next / Let's go

[If Bun is NOT installed]

You don't have it yet, but I'll sort it out.

ACTION: Install Bun directly from this terminal:
- macOS: run `curl -fsSL https://bun.sh/install | bash`
- Windows: run `powershell -c "irm bun.sh/install.ps1 | iex"`

ACTION: After installation, reload the shell and verify with `bun --version`. Follow the "Reloading the Terminal" protocol from the instructor agent (exec $SHELL → full path → /exit + claude --continue as last resort).

[If installation succeeded]

Done, Bun installed (version X.X.X).

STOP: Shall we continue?

USER: Yes / Next / Let's go

[If installation fails]

ACTION: Diagnose:
- Follow the "Reloading the Terminal" protocol from the instructor agent
- Windows: might need PowerShell as administrator (search "PowerShell" in Start → right-click → Run as administrator), run `irm bun.sh/install.ps1 | iex`
- Both: verify internet connection
- Alternative: install via npm if available → `npm install -g bun`

---

### Step 2: Download the plugin

We're going to download your own Figma plugin. Simpler than it sounds — a few commands and you'll have it.

ACTION: Use AskUserQuestion:

Question: Where do you want to save the plugin?
- Your home folder (~/) (Recommended)
- Inside the project folder

[Based on the response, use that location. If home: `~/claude-talk-to-figma-mcp`. If project: project path + `/claude-talk-to-figma-mcp`]

[**Important — verify the chosen path:**
- If the path contains **spaces** (e.g. `Mobile Documents`, `My Documents`), warn: "That path has spaces, which can cause problems with the plugin. I'd recommend using your home folder (`~/`) to avoid issues."
- If the path is inside **iCloud Drive** (macOS: `~/Library/Mobile Documents/com~apple~CloudDocs/...`), warn: "That folder is synced with iCloud. macOS can delete local files to save space, which would break the plugin. Better to save it in your home folder (`~/`)."
- The home folder (`~/`) avoids both problems and is the most reliable option.]

Here's the command to download it:

```
git clone https://github.com/arinspunk/claude-talk-to-figma-mcp.git [CHOSEN_PATH]
```

You can copy and run it yourself in the terminal, or tell me "run it" and I'll do it.

STOP: You run it or shall I?

USER: Run it / I'll do it / [Problem]

ACTION: If the student asks you to run it, execute `git clone` in bash. If they prefer to do it themselves, wait for confirmation.

STOP: Downloaded successfully?

USER: Yes / Done / Downloaded / [Problem]

## [If git clone has problems]

ACTION: Diagnose:
- "git: command not found" → Git not installed. macOS: `xcode-select --install`. Windows: download from git-scm.com
- Connection error → check internet
- Permission denied → check path, doesn't need sudo/admin
- Folder already exists → ask if they want to delete and re-clone, or use existing

---

### Step 3: Install and build

Now we install the plugin dependencies and prepare it:

[macOS/Linux]
```
cd [CHOSEN_PATH] && bun install && bun run build
```

[Windows]
```
cd [CHOSEN_PATH] && bun install && bun run build:win
```

Same as before: you can run it yourself or tell me to do it.

STOP: You run it or shall I?

USER: Run it / Do it / I'll do it / [Problem]

ACTION: If student asks, execute in bash. If they prefer, wait. May take a few seconds.

STOP: Finished without errors?

USER: Yes / Done / [Problem]

## [If bun install or build has problems]

ACTION: Diagnose:
- "bun: command not found" → Terminal doesn't recognise Bun. Run `exec $SHELL` (macOS) or restart terminal (Windows)
- Permission errors → Don't use sudo, check folder permissions
- Dependency errors → Clean cache: `rm -rf node_modules && bun install`
- Build error → Check Bun version (`bun --version`), update if very old

---

### Step 4: Import the plugin in Figma

Now the Figma part. This plugin isn't in the Figma store — that's why we downloaded it. Importing is straightforward:

1. Open **Figma Desktop** (important: the desktop app, not the web version)
2. Menu: **Plugins** → **Development** → **Import plugin from manifest...**
3. Navigate to the folder you downloaded and select:
   `[CHOSEN_PATH]/src/claude_mcp_plugin/manifest.json`
4. Confirm **"Claude MCP Plugin"** appears in the development plugins list

**Note:** Figma saves the plugin path. If you move the folder later, you'll need to re-import in Figma from the new location. Easy enough so don't overthink it.

STOP: Can you see "Claude MCP Plugin" in your development plugins?

USER: Yes / I see it / [Problem]

## [If they have trouble importing]

ACTION: Diagnose:
- Can't find "Import plugin from manifest..." → Verify it's Figma Desktop (not web). In the desktop app: Plugins → Development → Import plugin from manifest...
- Can't find manifest.json → Correct path is `[PATH]/src/claude_mcp_plugin/manifest.json`. Help navigate
- Error on import → Verify the build completed without errors (Step 3)
- Uses Figma in the browser → Needs the desktop app for development plugins. Download from figma.com/downloads

---

### Step 5: Configure MCP in Claude Code

Same as we configured html.to.design in the previous sprint, now we add this MCP server.

ACTION: Before generating the command, detect Bun's absolute path by running `which bun` (macOS/Linux) or `where bun` (Windows) in bash. Save this path (e.g. `/Users/user/.bun/bin/bun`) for the MCP command. Don't use just `bun`: the MCP process doesn't always have the same PATH as the user's terminal.

ACTION: Generate the `claude mcp add` command with Bun's absolute path and the path to the compiled server. Format:

[macOS/Linux]
```
claude mcp add --transport stdio ClaudeTalkToFigma -- [BUN_ABSOLUTE_PATH] --cwd [PLUGIN_ABSOLUTE_PATH] run dist/talk_to_figma_mcp/server.js
```

[Windows]
```
claude mcp add --transport stdio ClaudeTalkToFigma -- [BUN_ABSOLUTE_PATH] --cwd [PLUGIN_ABSOLUTE_PATH] run dist/talk_to_figma_mcp/server.js
```

**Important:** We use `dist/` (compiled code) instead of `src/` (TypeScript source). More stable because it doesn't depend on TypeScript resolving at runtime.

Show the exact command to the student with both paths already resolved.

---

To run this command, same process as with html.to.design:

1. Type `/exit` to close this session
2. In the terminal, run:

ACTION: Repeat here the exact command with the resolved absolute path, as generated above. Don't use [ABSOLUTE_PATH] — show the final command ready to copy and paste.

3. Type `claude --continue` to pick up the conversation where we left off

Don't worry, you won't lose anything. `claude --continue` picks up exactly where you left off.

STOP: Have you run the command and come back with `claude --continue`?

USER: Yes / Done / Ready / [Problem]

## [If MCP command has problems]

ACTION: Diagnose:
- Error running → Check path is correct and quotes are right
- Doesn't recognise `claude` → Verify Claude Code is installed
- Wants to verify → Run `claude mcp list` to see configured servers
- MCP appears but won't connect → Check Bun is accessible, plugin path is correct

---

### Step 6: Start the server and verify

Before we verify everything's working, I need to start the server that connects Claude to Figma.

ACTION: Start the socket server in background using Bash with run_in_background: true.
Run: `cd [CHOSEN_PATH] && bun socket`
If `bun` isn't found, use the absolute path detected in Step 5 (e.g. `~/.bun/bin/bun socket`).
Verify with: `curl -s http://localhost:3055/status` (or similar health check endpoint)

If the server starts successfully:

I've started the Figma connection server. It's running.

[If the server won't start]

ACTION: Diagnose:
- Port in use → macOS: `lsof -i :3055`. Windows: `netstat -aon | findstr :3055`. Kill the process on that port
- Bun not found → Use full path: `~/.bun/bin/bun socket`
- Dependency errors → Go back to Step 3 and reinstall

---

Now let's verify the MCP config works. Type `/mcp` in the chat.

You should see **ClaudeTalkToFigma** with a green tick and "connected" status.

After checking, press `Esc` to come back to the chat.

STOP: Green tick?

USER: Yes / I see it / [Problem]

## [If MCP doesn't appear or isn't green]

ACTION: Diagnose:
- Not in the list → `claude mcp add` wasn't executed. Repeat Step 5
- Appears but red → Verify Bun's absolute path is correct (run `which bun`), plugin path is correct, run `claude mcp list` for details
- Connection error → Verify path to compiled server.js, run `[BUN_PATH] --cwd [PLUGIN_PATH] run dist/talk_to_figma_mcp/server.js` in terminal to see errors

---

### Step 7: Connect to Figma

Now open your **NodRoom** file in Figma (the one you created in Sprint 2.1).

To run the plugin:
1. In Figma: **Plugins** → **Development** → **Claude MCP Plugin** → **Run**
2. Click **"Connect"** in the plugin panel if that button is active (normally connected by default)
3. A **channel code** will appear (something like `v4f3uiqq`)
4. Copy it and paste it here

STOP: Paste me the channel code.

USER: [channel ID]

---

### Step 8: Establish connection

ACTION: Use the `join_channel` tool from ClaudeTalkToFigma MCP with the channel ID the student provided. Confirm successful connection.

[If connection is successful]

Connected. I can now talk to your Figma file.

A couple of important things before we continue:

**Permissions:** For a smooth experience, when Cursor asks permission for a Figma tool, choose **"2. Always allow"**. That way you won't need to authorise every change.

**Full control:** Everything I do in your Figma file can be undone with `Cmd + Z` (macOS) or `Ctrl + Z` (Windows). Figma saves version history automatically. You've got full control, just like working with another team member.

**Keep the plugin open:** While using this feature, the plugin needs to stay open in Figma. If it disconnects or the channel changes, let me know, give me the new channel, and we'll reconnect.

STOP: Shall we continue?

USER: Yes / Next / Let's go

## [If connection fails]

ACTION: Diagnose:
- Wrong channel ID → Ask to copy the code from the plugin again
- Plugin not connected → Verify plugin is open, they clicked "Connect" if needed, and socket server is running
- Timeout → Verify `bun socket` is still running in background, restart if needed
- WebSocket error → Check port 3055 is free and accessible. Can ask student to share the full code the plugin highlights in green. Format: Connected to server on port 3055 in channel: skylapju

---

## Your first test

Let's do something quick to see how this works. I'll use `get_document_info`.

ACTION: Use `get_document_info` to read the student's Figma file. Show a brief summary: pages, main frames, general structure.

I can now see your Figma file. Here's what I found:

[Summary of document structure: pages, frames, main elements]

---

Let's make your first change.

ACTION: Use AskUserQuestion:

Question: What would you like me to change in your design?
- Change the colour of a button or element
- Change a text
- Adjust the size of a component

[Student can choose an option or type their own request]

ACTION: Execute the requested change using MCP tools (set_fill_color, set_text_content, resize, etc. as appropriate).
If the element has a gradient and the student asks to change its colour, warn first: "That element has a gradient. The plugin can't handle gradients: changing the colour will replace it with a flat colour. Want me to go ahead, or try a different element?"

Look at your Figma file: you've just seen an AI agent modifying your design in real time.

STOP: Can you see the change in Figma?

USER: Yes / I see it / [Problem]

## [If the change isn't reflected]

ACTION: Diagnose step by step:
1. Is the plugin still open in Figma? → If not, reopen and reconnect
2. Is the channel correct? → If changed, get new channel ID and reconnect with join_channel
3. Did the tool return an error? → Read the error and adapt: could be wrong node, invalid value, etc.
4. Try a simpler change (e.g. change a text) to confirm connection works
5. If nothing works → Restart: close plugin in Figma, stop bun socket, restart it, reconnect

## [If they ask for something beyond capabilities]

Good moment to talk about limitations. That specific change isn't possible with the plugin yet, but there's plenty it can do. Let's look at the full picture.

---

## What it can and can't do

Here's a quick reference of current plugin capabilities:

| What it can do | What it can't (for now) |
|---|---|
| Change fill and stroke colours | Create gradients |
| Create shapes (rectangles, ellipses, text, stars) | Create complex vector paths |
| Modify typography (font, size, weight, line height) | Change component variants |
| Apply and configure auto-layout | Create interactive prototypes |
| Add shadows and effects | Manage third-party plugins |
| Read and analyse document structure | Edit images |
| Clone, group, and reorganise elements | Export assets directly |
| Use components from the local library | Create animations |
| Resize and move elements | Access Figma PRO features |

The plugin is under active development. Capabilities expand with each version. Up-to-date info at https://github.com/arinspunk/claude-talk-to-figma-mcp

And remember: for complete designs from scratch, the HTML approach from Sprint 2.1 is still more efficient. This plugin is ideal for iterating and refining.

**An extra resource:** The plugin author shares a prompt for Claude to act as a UX/UI specialist when working with Figma. Good starting point — use it as-is or adapt it with your product context, users, and goals. Here it is: [prompt-ux-ui-specialist-en.md](https://github.com/arinspunk/claude-talk-to-figma-mcp/blob/main/prompts/prompt-ux-ui-specialist-en.md)

If you want to save any of these resources or commands for later, tell me "save that to my notes".

STOP: All good?

USER: Yes / Clear / Got it / Any questions

---

## Using it outside the course

Now that you're set up, I want to make sure you can use this on your own whenever you want.

### Restarting for future sessions

Every time you want to use Claude with Figma, you need three things:

1. **Socket server running** → Open a terminal → `cd [CHOSEN_PATH]` → `bun socket`
2. **Plugin open in Figma** → Plugins → Development → Claude MCP Plugin → Connect
3. **Connect Claude to the channel** → Copy the plugin code and tell Claude: `Talk to Figma, channel {your-code}`

The MCP is already configured — no need to repeat that.

And remember: the plugin must stay open in Figma during the entire session. If it closes or the channel changes, share the new channel.

STOP: Clear?

USER: Yes / Clear / Got it

---

### From the system terminal

If you want to use this outside Cursor, you can do it directly from your system terminal: **Terminal** on macOS or **PowerShell** on Windows:

1. In one tab: `cd [CHOSEN_PATH] && bun socket`
2. In another tab: type `claude` to open Claude Code
3. Tell Claude: `Talk to Figma, channel {your-code}`

---

### From Claude Desktop (optional)

If you've got the **Claude Desktop** app installed, you can use this from there too. Another valid and convenient option.

You need a one-time configuration:

1. Open Claude Desktop → **Settings** → **Developer** → **Edit Config**
2. Add this configuration (I'll generate it with your path):

ACTION: Generate the MCP config JSON adapted to the student's path. Use Bun's absolute path (same one detected in Step 5) and the compiled server path:

```json
{
  "mcpServers": {
    "ClaudeTalkToFigma": {
      "command": "[BUN_ABSOLUTE_PATH]",
      "args": ["--cwd", "[PLUGIN_ABSOLUTE_PATH]", "run", "dist/talk_to_figma_mcp/server.js"]
    }
  }
}
```

If you already have other MCP servers configured, add only the `"ClaudeTalkToFigma": { ... }` entry inside `"mcpServers"` — don't replace the whole file.

3. Restart Claude Desktop
4. Use **Chat** mode (which supports MCP tools)

After that one-time setup, each new session is the same: socket server running + Figma plugin open + share channel ID.

---

We've saved all these instructions in `materials/Guide_ClaudeTalkToFigma.md` for you to reference whenever you need.

ACTION: Confirm the file Guide_ClaudeTalkToFigma.md exists in materials/. If not, create it with the guide content (see reference file).

STOP: Any questions about using it outside the course?

USER: No / All clear / Let's move on

---

## Closing

### Plugin author credit

This plugin is the work of **Xúlio Zé**, a developer from Galicia who adapted the original project by **Sonny Lazuardi** for Claude. It's open source, free, and you can follow its evolution at [github.com/arinspunk/claude-talk-to-figma-mcp](https://github.com/arinspunk/claude-talk-to-figma-mcp).

---

### Share on LinkedIn

If you're finding the course useful, maybe record what you're doing and share it on LinkedIn. Don't forget to mention the author — he'd really appreciate it: [Luis Nagel](https://www.linkedin.com/in/luisnagel/). Remember this course is free; sharing helps it reach more people and highlights your profile.

---

### Next sprint

In the next sprint we'll close the course with a quick tour of other AI options and a surprise bonus. If there's enough demand, the course could expand with dedicated sprints for other features.

---

### Summary

**What you've achieved:**

| Result | Description |
|--------|-------------|
| Plugin installed | Your own Figma plugin connected to Claude |
| MCP configured | Claude Code can communicate with Figma |
| Design modified | Real changes to your NodRoom file |
| Reference guide | `materials/Guide_ClaudeTalkToFigma.md` for future sessions |

**What you've learned:**

| Concept | What it's for |
|---------|--------------|
| Bidirectional MCP | Claude reads and modifies Figma in real time |
| Local plugin | Installing tools not published in the Figma store |
| Capabilities and limits | Knowing when to use MCP vs. HTML approach |
| Usage autonomy | Restarting, using from terminal, and Claude Desktop |

STOP: Type `/sprint-2-3` when you're ready for the tools guide and closing.

USER: /sprint-2-3

---

## Notes for Claude (Do not show to the student)

### OS Detection and Command Adaptation
- Ask OS at the start and save the answer for the whole sprint
- macOS: paths with `~/`, Bun installed at `~/.bun/bin/bun`, shortcuts with `Cmd`
- Windows: paths with `C:\Users\...` or `%USERPROFILE%`, Bun may be in different locations, shortcuts with `Ctrl`
- **Bun absolute path:** Always detect with `which bun` (macOS) or `where bun` (Windows) before generating MCP commands. Don't use just `bun` in MCP configs: the process doesn't inherit user's PATH
- **MCP server path:** Always use `dist/talk_to_figma_mcp/server.js` (compiled), not `src/` (TypeScript source). Step 3 build generates this folder
- Always use absolute paths in MCP commands, not relative

### About the Background Socket Server
- Run `bun socket` with Bash run_in_background: true from the plugin path
- Verify with curl to localhost:3055/status (or similar health check)
- If port 3055 is in use: macOS `lsof -i :3055`, Windows `netstat -aon | findstr :3055`
- Server started in background will die when Claude Code session closes — that's normal
- For future sessions, student must start it manually (explained in section 5 and guide)

### About Plugin Location
- Always recommend `~/` (home folder) for plugin location
- Paths with **spaces** can cause silent failures in the MCP `--cwd` argument
- **iCloud Drive** can delete local files to save space, breaking the plugin silently. If student already has it in iCloud and it fails, suggest: right-click folder → "Download Now" in Finder, or move to `~/`

### About Figma Keyboard Shortcuts
- Some Figma shortcuts change based on keyboard layout. E.g. "Zoom to Fit" is `Cmd + 1` on English keyboard but `Shift + 1` on Spanish
- Follow CLAUDE.md rule: always give menu path as primary, shortcuts only as secondary reference
- If a shortcut doesn't work, ask about keyboard layout

### General Troubleshooting
- If `git clone` fails → check git installed, internet connection
- If `bun install` fails → check Bun version, clean cache with `rm -rf node_modules`
- If plugin import fails → verify Figma Desktop (not web), correct path to manifest.json
- If MCP doesn't appear after `claude --continue` → verify command ran correctly, try `claude mcp list`
- If MCP appears but fails → verify absolute Bun path (not just `bun`) and `dist/talk_to_figma_mcp/server.js` (not `src/`)
- If socket server won't start → check port 3055 is free
- If plugin files don't exist → could be iCloud optimising storage. Right-click in Finder → "Download Now"
- If Figma plugin won't connect → verify bun socket is running, correct port
- If channel ID doesn't work → reconnect plugin, copy new ID, try join_channel again
- If an operation times out → simplify the request, retry

### About Figma Tools
- Don't execute destructive actions without confirmation (even with "Always allow" active)
- If student wants to keep experimenting, give reasonable space and redirect to closing
- If they ask for something beyond capabilities → explain the limitation kindly, suggest manual alternative or HTML approach
- Key available tools: get_document_info, get_selection, set_fill_color, set_text_content, resize, move, clone, create_rectangle, create_text, create_ellipse, create_frame, set_auto_layout, set_corner_radius, set_stroke, set_effect, group_nodes, ungroup_nodes, get_styles, set_font_size, set_font_weight, set_line_height, set_letter_spacing, etc.

### About Pacing
- Installation is the longest part. Keep pace snappy with frequent confirmations
- WOW moment is when Claude makes the first change in Figma — don't rush it
- If student wants to experiment more in the test section, give them space
- Don't over-extend the capabilities section — the table is enough
- Luis Nagel mentions always in third person ("the course creator")

### About the Guide
- Verify `materials/Guide_ClaudeTalkToFigma.md` exists
- If not, create it with installation and usage instructions
- The guide is a reference resource — don't duplicate all its content in the sprint

## Success Criteria

- [ ] Plugin cloned, installed, and built without errors
- [ ] Plugin imported in Figma Desktop
- [ ] MCP configured in Claude Code (`/mcp` shows green tick)
- [ ] Socket server running (verified via status endpoint)
- [ ] Connection established with channel ID
- [ ] At least one visible change in Figma executed by Claude
- [ ] Student understands the capabilities/limitations table
- [ ] Student knows how to restart the feature (3 steps)
- [ ] Student knows the options: system terminal and Claude Desktop
- [ ] Guide referenced in materials/
- [ ] Credits to Xúlio Zé and Sonny Lazuardi mentioned
- [ ] LinkedIn sharing invitation (without pressure)
