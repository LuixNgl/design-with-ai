# Claude Talk to Figma — Installation and Usage Guide

## What It Is

A plugin that lets Claude modify your Figma designs in real time through conversation. It's open source, free, and works with Claude Code, Claude Desktop, or any MCP-compatible tool.

Created by **Xúlio Zé** (Claude adaptation) from the original project by **Sonny Lazuardi**.

- Repository: [github.com/arinspunk/claude-talk-to-figma-mcp](https://github.com/arinspunk/claude-talk-to-figma-mcp)

---

## Requirements

- **Figma Desktop** (doesn't work from the web version)
- **Node.js** (needed for npx — download from [nodejs.org](https://nodejs.org/) if you don't have it)
- **Disk space:** ~500 MB free (plugin dependencies)
- **Claude Code**, **Claude Desktop**, or any MCP-compatible tool

---

## First Time: Installation

### 1. Download the plugin and start the server

A single command downloads the plugin, installs dependencies, builds the project, and starts the connection server:

```bash
npx claude-talk-to-figma-mcp ~
```

The command creates a `claude-talk-to-figma-mcp/` subfolder inside the path you specify. With `~`, the plugin ends up at `~/claude-talk-to-figma-mcp/`. You can replace `~` with another path if you prefer.

> **Recommendation:** Save the plugin in your home folder (`~/` on macOS/Linux, `%USERPROFILE%` on Windows). Avoid paths with spaces or folders synced with iCloud/OneDrive, as they can cause problems.

The server is ready when you see something like:

```
[INFO] Status endpoint available at http://localhost:3055/status
[INFO] New client connected: client_...
```

**Leave this terminal open** while you work with the plugin.

### 2. Import the plugin in Figma

1. Open **Figma Desktop** (not the web version)
2. Open or create any Figma Design file (the plugins menu only appears with a document open)
3. Menu: **Plugins** → **Development** → **Import plugin from manifest...**
4. Navigate to: `~/claude-talk-to-figma-mcp/src/claude_mcp_plugin/manifest.json`
5. Confirm "Claude MCP Plugin" appears

> **Note:** You only need to import it the first time. After that it appears directly in the plugin menu.

### 3. Configure MCP in Claude Code

```bash
claude mcp add ClaudeTalkToFigma -- npx -p claude-talk-to-figma-mcp@latest claude-talk-to-figma-mcp-server
```

If you have a Claude Code session open, exit with `/exit`, run the command, and return with `claude --continue`.

Verify it works: type `/mcp` in Claude Code and check that **ClaudeTalkToFigma** shows a green tick.

---

## Configure in Claude Desktop

If you prefer using Claude Desktop instead of Claude Code:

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

---

## Each New Session (3 Steps)

Every time you want to use Claude with Figma, you need these three steps. The MCP is already configured from installation — no need to repeat that.

> **Important:** The socket server shuts down every time you close the terminal where it was running. That's normal — just start it again when you come back.

### 1. Start the socket server

Open a terminal and run:

```bash
npx claude-talk-to-figma-mcp ~
```

Alternative (if you've already got the plugin downloaded):

```bash
cd ~/claude-talk-to-figma-mcp && bun run socket
```

(On Windows: use the corresponding path, e.g. `%USERPROFILE%\claude-talk-to-figma-mcp`)

Leave this terminal open while you work.

### 2. Open the plugin in Figma

1. Open your file in Figma Desktop
2. Menu: right-click on canvas → **Plugins** → **Claude MCP Plugin**

> **Note:** Only the first time you need to import from manifest.json. After that it appears in the plugin menu like any other plugin.

3. Click **"Connect"** in the plugin panel
4. A **channel code** will appear (e.g. `v4f3uiqq`)

### 3. Connect Claude to the channel

Copy the code from the plugin and tell Claude:

```
Talk to Figma, channel v4f3uiqq
```

(Replace `v4f3uiqq` with your channel code)

**Important:** Keep the plugin open in Figma throughout the session. If it disconnects or the channel changes, share the new channel with Claude.

---

## What It Can / Can't Do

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

The plugin is under active development. Capabilities expand with each version.

**Recommendation:** For complete designs from scratch, the HTML + html.to.design approach is more efficient. This plugin is ideal for iterating and refining existing designs.

---

## Troubleshooting

### Error "npx: command not found"

Node.js isn't installed. Download and install it from [nodejs.org](https://nodejs.org/) (LTS version). Close and reopen the terminal after installing.

### Error "Expected manifest.api to have type string"

You selected the wrong manifest.json. The correct file is at `src/claude_mcp_plugin/manifest.json` inside the plugin folder (not the manifest.json at the root).

### Socket server won't start

- Verify Node.js is installed: `node --version`
- Check port 3055 is free:
  - macOS: `lsof -i :3055`
  - Windows: `netstat -aon | findstr :3055`
- If the port is in use, kill the process occupying it

### Figma plugin won't connect

- Verify the socket server is running (the terminal where you ran npx should be open)
- Verify you're using **Figma Desktop**, not the web version
- Close and reopen the plugin in Figma
- Restart the socket server

### Channel ID doesn't work

- Reconnect the plugin in Figma (click Disconnect then Connect)
- Copy the new channel code
- Share it with Claude again

### Operation times out or errors

- Simplify the request (ask for smaller changes)
- Verify the plugin is still open in Figma
- Reconnect if needed

### MCP doesn't appear in Claude Code

- Check with `claude mcp list`
- If it's not there, run the `claude mcp add` command again
- If it appears in red, verify the socket server is running

### Plugin files disappear (macOS)

If you saved the plugin in an iCloud-synced folder, macOS can delete local files to save space. Fix:
- Right-click the folder in Finder → "Download Now"
- Or better: move the plugin to `~/` (outside iCloud)

---

## Recommended Design Prompt

The plugin author shares a prompt for Claude to act as a UX/UI specialist when working with Figma. You can use it as a base and adapt it with your product, user, and goals context:

[prompt-ux-ui-specialist-en.md](https://github.com/arinspunk/claude-talk-to-figma-mcp/blob/main/prompts/prompt-ux-ui-specialist-en.md)

---

## Credits

- **Xúlio Zé** (Claude adaptation): [github.com/arinspunk](https://github.com/arinspunk)
- **Sonny Lazuardi** (original project): [github.com/sonnylazuardi](https://github.com/sonnylazuardi)
- Licence: MIT
