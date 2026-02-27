# Sprint 2.2: Claude talks to Figma

This is a key sprint where we'll explore a lesser-known tool with serious potential.

There's a lot of noise about whether new apps like Pencil.dev will replace Figma. Before we give in to FOMO and migrate our files to tools that may still be finding their feet, it's worth knowing what Figma can already do.

What you're about to achieve: I (Claude Code) will be able to make changes to your Figma file in real time, while we talk.

Before we start, let me set expectations: the plugin we're going to use is an open-source project under active development. It has limitations, but what it can do is already very useful and, more importantly, it'll open your mind to what's coming.

When to use this vs. the HTML approach from the previous sprint? For creating complete designs from scratch, the HTML flow is still more efficient. This plugin shines when you already have a design and want to iterate on it without leaving the conversation.

STOP: Let's get into it?

USER: Yes / Let's go / Next

---

## Installation

We'll set everything up step by step. The installation is four steps, but I'll handle the technical bit. You'll just need to import the plugin in Figma and run one command.
You'll need to grant permissions quite a few times during setup. I'd suggest using option 2 `always allow` to speed things up.

STOP: Shall we start the installation?

USER: Yes / Let's go / Next

---

### Step 1: Download the plugin and start the server

I'll download and set up the plugin for you. I just need to know where to save it.

ACTION: Use AskUserQuestion:

Question: Where do you want to save the plugin?
- Your home folder (~/) (Recommended)
- Inside the project folder

[Based on the response, use that location as the npx command argument. If home: `~`. If project: the project path. The npx command will automatically create a `claude-talk-to-figma-mcp/` subfolder inside the chosen path.]

[**Important — verify the chosen path:**
- If the path contains **spaces** (e.g. `Mobile Documents`, `My Documents`), warn: "That path has spaces, which can cause problems with the plugin. I'd recommend using your home folder (`~/`) to avoid issues."
- If the path is inside **iCloud Drive** (macOS: `~/Library/Mobile Documents/com~apple~CloudDocs/...`), warn: "That folder is synced with iCloud. macOS can delete local files to save space, which would break the plugin. Better to save it in your home folder (`~/`)."
- The home folder (`~/`) avoids both problems and is the most reliable option.]

I'm downloading and setting up the plugin. Might take a few seconds — you don't need to do anything.

ACTION: Run the following command in Bash with `run_in_background: true`:
`npx claude-talk-to-figma-mcp [CHOSEN_PATH]`

[If npx asks for install confirmation, it may need to run without `run_in_background` the first time to accept the prompt, then restart in background.]

ACTION: Check periodically if the server is ready by running:
`curl -s http://localhost:3055/status`
Repeat every 5-10 seconds until it responds. When the server responds, inform the student.

[If the server starts successfully]

Done. The plugin is downloaded and the Figma connection server is running.

STOP: Shall we continue?

USER: Yes / Next / Let's go

## [If there are problems with npx or the server]

ACTION: Diagnose:
- "npx: command not found" → Node.js isn't installed. Tell the student to download and install it from [nodejs.org](https://nodejs.org/) (LTS version). After installing, they may need to reload the terminal (follow the "Reloading the Terminal" protocol from the instructor agent)
- Connection error → check internet
- Permission denied → check path, doesn't need sudo/admin
- Folder already exists → ask if they want to delete and re-clone, or use existing
- Server doesn't respond → Verify with `curl -s http://localhost:3055/status`
- Port in use → macOS: `lsof -i :3055`. Windows: `netstat -aon | findstr :3055`. Kill the process on that port
- Timeout or process stopped → Retry the npx command. If it persists, try manually: `cd [CHOSEN_PATH]/claude-talk-to-figma-mcp && npm install && npm run build && npm run socket`

---

### Step 2: Import the plugin in Figma

Now the Figma part. This plugin isn't in the Figma store — that's why we downloaded it. Importing is straightforward:

1. Open **Figma Desktop** (important: the desktop app, not the web version)
2. Make sure your **NodRoom** file from Sprint 2.1 is open — the Plugins menu only appears with a document open
3. Menu: **Plugins** → **Development** → **Import plugin from manifest...**
4. Navigate to the plugin folder and select the file (careful — don't pick the first `manifest.json` you find):
   `[CHOSEN_PATH]/claude-talk-to-figma-mcp/src/claude_mcp_plugin/manifest.json`
5. Confirm **"Claude MCP Plugin"** appears in the development plugins list

**Note:** Figma saves the plugin path. If you move the folder later, you'll need to re-import in Figma from the new location. Easy enough so don't overthink it.

STOP: Can you see "Claude MCP Plugin" in your development plugins?

USER: Yes / I see it / [Problem]

## [If they have trouble importing]

ACTION: Diagnose:
- Can't find "Import plugin from manifest..." → Verify it's Figma Desktop (not web). In the desktop app: Plugins → Development → Import plugin from manifest...
- Can't find manifest.json → Correct path is `[CHOSEN_PATH]/claude-talk-to-figma-mcp/src/claude_mcp_plugin/manifest.json`. Help navigate
- Error "Expected manifest.api to have type string" → The student selected the wrong manifest.json (probably the one at the plugin root instead of `src/claude_mcp_plugin/`). Point them to the correct path
- Error on import → Verify the download from Step 1 completed without errors
- Uses Figma in the browser → Needs the desktop app for development plugins. Download from figma.com/downloads

---

### Step 3: Configure MCP in Claude Code

ACTION: Before showing the command to the student, run in Bash:
- macOS/Linux: `which npx`
- Windows: `where npx`

Use the absolute path obtained to build the final command. Show the student a ready-to-copy command with the real path from their system instead of bare `npx`.

Now we add this MCP server to Claude Code.

1. Type `/exit` to close this session
2. In this terminal, run the following command:

```bash
claude mcp add ClaudeTalkToFigma -- /absolute/path/to/npx -p claude-talk-to-figma-mcp@latest claude-talk-to-figma-mcp-server
```

[Replace `/absolute/path/to/npx` with the real result of `which npx` or `where npx` before showing this block to the student]

3. Type `claude --continue` to pick up where we left off

Once you've run `claude --continue` and you're back, let me know here.

STOP: Let me know when you're back with `claude --continue`.

USER: Yes / Done / I'm back / [Problem]

ACTION: When the student returns, the socket server from Step 1 has stopped (expected after `/exit`). Check with `curl -s http://localhost:3055/status`. If it doesn't respond, restart it in Bash with `run_in_background: true` running `cd [CHOSEN_PATH]/claude-talk-to-figma-mcp && bun run socket`. Wait until it responds before continuing.

## [If MCP command has problems]

ACTION: Diagnose:
- Doesn't recognise `claude` → Verify Claude Code is installed
- Wants to verify → Run `claude mcp list` to see configured servers

---

Now let's verify the MCP config works. Type `/mcp` in the chat.

You should see **ClaudeTalkToFigma** with a green tick and "connected" status.

After checking, press `Esc` to come back to the chat.

STOP: Green tick?

USER: Yes / I see it / [Problem]

## [If MCP doesn't appear or isn't green]

ACTION: Diagnose:
- Not in the list → `claude mcp add` wasn't executed. Repeat Step 3
- Appears but red/failed → The socket server from Step 1 might not be running. Verify with `curl -s http://localhost:3055/status`. If it doesn't respond, restart: run `npx claude-talk-to-figma-mcp [CHOSEN_PATH]` in Bash with `run_in_background: true` and wait for it to respond

---

### Step 4: Connect to Figma

Your **NodRoom** file should already be open in Figma. You may still have the Development plugins list open from Step 2 — either way:

1. **Plugins** → **Development** → **Claude MCP Plugin** → **Run**
2. Click **"Connect"** in the plugin panel if that button is active (normally connected by default)
3. A **channel code** will appear (something like `v4f3uiqq`)
4. Copy it and paste it here

STOP: Paste me the channel code.

USER: [channel ID]

---

### Step 5: Establish connection

ACTION: Use the `join_channel` tool from ClaudeTalkToFigma MCP with the channel ID the student provided. Confirm successful connection.

[If connection is successful]

Connected. I can now talk to your Figma file.

A couple of important things before we continue:

**Permissions:** For a smooth experience, when Cursor asks permission for a Figma tool, choose **"2. Always allow"**. That way you won't need to authorise every change.

**Full control:** Everything I do in your Figma file can be undone — just use **Edit** → **Undo** in Figma (`Cmd + Z` (Mac) / `Ctrl + Z` (Windows)). Figma saves version history automatically. You've got full control, just like working with another team member.

**Keep the plugin open:** While using this feature, the plugin needs to stay open in Figma. If it disconnects or the channel changes, let me know, give me the new channel, and we'll reconnect.

STOP: Shall we continue?

USER: Yes / Next / Let's go

## [If connection fails]

ACTION: Diagnose:
- Wrong channel ID → Ask to copy the code from the plugin again
- Plugin not connected → Verify plugin is open, they clicked "Connect" if needed, and socket server is running
- Timeout → Verify that the websocket is still running in background, restart if needed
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
5. If nothing works → Restart: close plugin in Figma, stop the server, restart it (see Notes for Claude), reconnect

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

## Your turn

Now that you know what it can do, good time to try it yourself. Ask me for 2 or 3 changes to your design: tweak colours, move elements, change typography, reorganise something... Think of it as directing a junior designer.

STOP: Let me know when you're done experimenting and ready to move on.

USER: Done / Let's continue / Next

ACTION: Execute whatever changes the student requests using MCP tools. If they ask for something beyond capabilities, explain the limitation and suggest an alternative. Don't limit the number of changes — let them explore. When they say they want to continue, move to the next section.

---

## Using it outside the course

Now that you're set up, I want to make sure you can use this on your own whenever you want.

### Restarting for future sessions

Every time you want to use Claude with Figma, you need three things:

1. **Socket server running** → Open a terminal → run `npx claude-talk-to-figma-mcp [CHOSEN_PATH]` (or from the plugin folder: `cd [CHOSEN_PATH]/claude-talk-to-figma-mcp && bun run socket`)
2. **Plugin open in Figma** → Plugins → Development → Claude MCP Plugin → Connect
3. **Connect Claude to the channel** → Copy the plugin code and tell Claude: `Talk to Figma, channel {your-code}`

The MCP is already configured — no need to repeat that.

And remember: the plugin must stay open in Figma during the entire session. If it closes or the channel changes, share the new channel.

STOP: Clear?

USER: Yes / Clear / Got it

---

### From the system terminal

If you want to use this outside Cursor, you can do it directly from your system terminal: **Terminal** on macOS or **PowerShell** on Windows:

1. In one tab: `npx claude-talk-to-figma-mcp [CHOSEN_PATH]`
2. In another tab: type `claude` to open Claude Code
3. Tell Claude: `Talk to Figma, channel {your-code}`

---

### From Claude Desktop (optional)

If you've got the **Claude Desktop** app installed, you can use this from there too. Another valid and convenient option.

You need a one-time configuration:

1. Open Claude Desktop → **Settings** → **Developer** → **Edit Config**
2. Add this configuration:

```json
{
  "mcpServers": {
    "ClaudeTalkToFigma": {
      "command": "npx",
      "args": ["-p", "claude-talk-to-figma-mcp@latest", "claude-talk-to-figma-mcp-server"]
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

This plugin is the work of **Xúlio Zé**, a developer from Galicia (Spain) who adapted the original project by **Sonny Lazuardi** for Claude. It's open source, free, and you can follow its evolution at [github.com/arinspunk/claude-talk-to-figma-mcp](https://github.com/arinspunk/claude-talk-to-figma-mcp).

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

### About the npx Command and Background Server
- Run `npx claude-talk-to-figma-mcp [PATH]` with Bash `run_in_background: true`
- This command clones the repo, installs dependencies, builds, and starts the websocket server
- Verify the server is ready with `curl -s http://localhost:3055/status` — repeat every 5-10 seconds until it responds
- **Plugin path:** The npx command creates a `claude-talk-to-figma-mcp/` subfolder inside the chosen path. If the student chooses `~`, the plugin ends up at `~/claude-talk-to-figma-mcp/`. All paths to plugin files must include this subfolder
- If npx asks for interactive install confirmation, it may need to run without background first. In that case, run normally, wait for it to complete, and if it blocks the terminal, kill it and restart with `cd [CHOSEN_PATH]/claude-talk-to-figma-mcp && bun run socket` in background
- If the server goes down during the sprint, restart with: `cd [CHOSEN_PATH]/claude-talk-to-figma-mcp && bun run socket` in Bash with `run_in_background: true`

### When the student returns with claude --continue (steps in order)
When the student comes back after `/exit`, do this in order before continuing:

1. **Verify MCP registration:** Run `claude mcp list` in Bash.
   - If `ClaudeTalkToFigma` appears: correct, move to step 2.
   - If nothing appears: run `which npx` (macOS/Linux) or `where npx` (Windows) to get the absolute path, then run `claude mcp add ClaudeTalkToFigma -- [ABSOLUTE_NPX_PATH] -p claude-talk-to-figma-mcp@latest claude-talk-to-figma-mcp-server` (substituting the real path).
     - If the command returns **"already exists"** → the MCP is registered in a different scope but will still load. Continue to step 2 without asking the student to repeat the cycle.
     - If the command **succeeds** (registered fresh) → tell the student: "Quick adjustment — type `/exit` and `claude --continue` one more time. Let me know when you're back." When they return, repeat from step 1.

2. **Verify socket server:** Run `curl -s http://localhost:3055/status`.
   - If no response: restart with `cd [CHOSEN_PATH]/claude-talk-to-figma-mcp && bun run socket` in Bash with `run_in_background: true`. Wait for it to respond before continuing.
   - If it responds: continue.

3. **Continue with the `/mcp` verification** as the script indicates.

### OS Detection
- The npx command is cross-platform, no OS-specific adaptation needed
- However, you still need to know the student's OS for:
  - Keyboard shortcuts: `Cmd` (macOS) vs `Ctrl` (Windows)
  - Troubleshooting commands: `lsof -i :3055` (macOS) vs `netstat -aon | findstr :3055` (Windows)
- If you don't know the student's OS from a previous sprint, detect from system context or ask only if needed for troubleshooting

### About Port 3055
- If port 3055 is in use: macOS `lsof -i :3055`, Windows `netstat -aon | findstr :3055`
- Server started in background will die when Claude Code session closes — that's normal
- For future sessions, student must start it manually (explained in "Using it outside the course" and the guide)

### About Plugin Location
- Always recommend `~/` (home folder) for plugin location
- Paths with **spaces** can cause silent failures
- **iCloud Drive** can delete local files to save space, breaking the plugin silently. If student already has it in iCloud and it fails, suggest: right-click folder → "Download Now" in Finder, or move to `~/`

### About Figma Keyboard Shortcuts
- Some Figma shortcuts change based on keyboard layout
- Follow CLAUDE.md rule: always give menu path as primary, shortcuts only as secondary reference
- If a shortcut doesn't work, ask about keyboard layout

### General Troubleshooting
- If `npx` not found → Node.js not installed. Install from nodejs.org (LTS version)
- If plugin import fails → verify Figma Desktop (not web), correct path to manifest.json
- If MCP doesn't appear after `claude --continue` → verify command ran correctly, try `claude mcp list`
- If MCP appears but fails → verify socket server is running (`curl -s http://localhost:3055/status`)
- If socket server won't start → check port 3055 is free
- If plugin files don't exist → could be iCloud optimising storage. Right-click in Finder → "Download Now"
- If Figma plugin won't connect → verify socket server is running, correct port
- If channel ID doesn't work → reconnect plugin, copy new ID, try join_channel again
- If an operation times out → simplify the request, retry

### About Figma Tools
- Don't execute destructive actions without confirmation (even with "Always allow" active)
- If student wants to keep experimenting, give reasonable space and redirect to closing
- If they ask for something beyond capabilities → explain the limitation kindly, suggest manual alternative or HTML approach
- Key available tools: get_document_info, get_selection, set_fill_color, set_text_content, resize, move, clone, create_rectangle, create_text, create_ellipse, create_frame, set_auto_layout, set_corner_radius, set_stroke, set_effect, group_nodes, ungroup_nodes, get_styles, set_font_size, set_font_weight, set_line_height, set_letter_spacing, set_text_align, etc.

### About Pacing
- Installation is faster with the new version, but still keep pace snappy with frequent confirmations
- WOW moment is when Claude makes the first change in Figma — don't rush it
- If student wants to experiment more in the test section, give them space
- Don't over-extend the capabilities section — the table is enough
- Luis Nagel mentions always in third person ("the course creator")

### About the Guide
- Verify `materials/Guide_ClaudeTalkToFigma.md` exists
- If not, create it with installation and usage instructions
- The guide is a reference resource — don't duplicate all its content in the sprint

## Success Criteria

- [ ] Plugin downloaded and installed via npx without errors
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
