# Claude Talk to Figma — Installation and Usage Guide

## What It Is

A plugin that lets Claude modify your Figma designs in real time through conversation. It's open source, free, and works with Claude Code, Claude Desktop, or any MCP-compatible tool.

Created by **Xúlio Zé** (Claude adaptation) from the original project by **Sonny Lazuardi**.

- Repository: [github.com/arinspunk/claude-talk-to-figma-mcp](https://github.com/arinspunk/claude-talk-to-figma-mcp)

---

## Requirements

- **Figma Desktop** (doesn't work from the web version)
- **Bun** (installed during the process, ~200 MB)
- **Disk space:** ~500 MB free (Bun + plugin + dependencies)
- **Claude Code**, **Claude Desktop**, or any MCP-compatible tool

---

## First Time: Installation

### macOS / Linux

**1. Install Bun** (if you don't have it):

```bash
curl -fsSL https://bun.sh/install | bash
```

If the terminal doesn't recognise `bun` after installing, use the full path: `~/.bun/bin/bun`. This is common with freshly installed tools.

**2. Clone the repository:**

```bash
git clone https://github.com/arinspunk/claude-talk-to-figma-mcp.git ~/claude-talk-to-figma-mcp
```

You can change `~/claude-talk-to-figma-mcp` to whatever path you prefer.

**3. Install dependencies and build:**

```bash
cd ~/claude-talk-to-figma-mcp && bun install && bun run build
```

**4. Import the plugin in Figma:**

1. Open Figma Desktop
2. Menu: **Plugins** → **Development** → **Import plugin from manifest...**
3. Navigate to: `~/claude-talk-to-figma-mcp/src/claude_mcp_plugin/manifest.json`
4. Confirm "Claude MCP Plugin" appears

**5. Configure MCP in Claude Code:**

```bash
claude mcp add --transport stdio ClaudeTalkToFigma -- ~/.bun/bin/bun --cwd ~/claude-talk-to-figma-mcp run dist/talk_to_figma_mcp/server.js
```

**Note:** We use Bun's absolute path (`~/.bun/bin/bun`) and the compiled file (`dist/`) instead of the source (`src/`). More reliable because the MCP process doesn't always inherit the user's PATH.

If you have a Claude Code session open, exit with `/exit`, run the command, and return with `claude --continue`.

---

### Windows

**1. Install Bun** (if you don't have it):

Open PowerShell as administrator:

```powershell
powershell -c "irm bun.sh/install.ps1 | iex"
```

Close and reopen the terminal.

**2. Clone the repository:**

```powershell
git clone https://github.com/arinspunk/claude-talk-to-figma-mcp.git %USERPROFILE%\claude-talk-to-figma-mcp
```

You can change `%USERPROFILE%\claude-talk-to-figma-mcp` to whatever path you prefer.

**3. Install dependencies and build:**

```powershell
cd %USERPROFILE%\claude-talk-to-figma-mcp && bun install && bun run build:win
```

Note: on Windows use `build:win` instead of `build`.

**4. Import the plugin in Figma:**

1. Open Figma Desktop
2. Menu: **Plugins** → **Development** → **Import plugin from manifest...**
3. Navigate to: `%USERPROFILE%\claude-talk-to-figma-mcp\src\claude_mcp_plugin\manifest.json`
4. Confirm "Claude MCP Plugin" appears

**5. Configure MCP in Claude Code:**

```powershell
claude mcp add --transport stdio ClaudeTalkToFigma -- %USERPROFILE%\.bun\bin\bun.exe --cwd %USERPROFILE%\claude-talk-to-figma-mcp run dist/talk_to_figma_mcp/server.js
```

**Note:** We use Bun's absolute path and the compiled file (`dist/`). Verify your Bun path with `where bun` in PowerShell.

If you have a Claude Code session open, exit with `/exit`, run the command, and return with `claude --continue`.

---

## Configure in Claude Desktop

If you prefer using Claude Desktop instead of Claude Code:

1. Open Claude Desktop → **Settings** → **Developer** → **Edit Config**
2. Add this configuration:

**macOS / Linux:**

```json
{
  "mcpServers": {
    "ClaudeTalkToFigma": {
      "command": "/Users/YOUR_USER/.bun/bin/bun",
      "args": ["--cwd", "/Users/YOUR_USER/claude-talk-to-figma-mcp", "run", "dist/talk_to_figma_mcp/server.js"]
    }
  }
}
```

**Windows:**

```json
{
  "mcpServers": {
    "ClaudeTalkToFigma": {
      "command": "C:\\Users\\YOUR_USER\\.bun\\bin\\bun.exe",
      "args": ["--cwd", "C:\\Users\\YOUR_USER\\claude-talk-to-figma-mcp", "run", "dist\\talk_to_figma_mcp\\server.js"]
    }
  }
}
```

Replace `YOUR_USER` with your username. If you already have other MCP servers configured, add only the `"ClaudeTalkToFigma": { ... }` entry inside `"mcpServers"`.

3. Restart Claude Desktop
4. Use **Chat** mode (which supports MCP tools)

---

## Each New Session (3 Steps)

Every time you want to use Claude with Figma, you need these three steps. The MCP is already configured from installation — no need to repeat that.

> **Important:** The socket server shuts down every time you exit Claude Code (`/exit`) or close the terminal. That's normal — just start it again when you come back.

### 1. Start the socket server

Open a terminal and run:

```bash
cd ~/claude-talk-to-figma-mcp && bun socket
```

(On Windows: use the corresponding path)

If `bun` isn't recognised, use the full path: `~/.bun/bin/bun socket` (macOS) or `%USERPROFILE%\.bun\bin\bun.exe socket` (Windows).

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

The MCP is already configured — no need to repeat that.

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

### Error "bun: command not found"

Most common error. Happens when the terminal doesn't recognise Bun after installation.

**Quick fix:** Use the full path instead of the short name:
- macOS: `~/.bun/bin/bun` instead of `bun`
- Windows: `%USERPROFILE%\.bun\bin\bun.exe` instead of `bun`

**Permanent fix:**
- macOS: run `exec $SHELL` to reload the terminal
- Windows: close and reopen the terminal or PowerShell
- If nothing works, close Cursor completely and reopen it

### MCP server path doesn't work

If the `claude mcp add` command errors or the MCP won't connect, it might be a path issue. Try the full path to the server file:

```bash
claude mcp add --transport stdio ClaudeTalkToFigma -- ~/.bun/bin/bun ~/claude-talk-to-figma-mcp/dist/talk_to_figma_mcp/server.js
```

On Windows:
```powershell
claude mcp add --transport stdio ClaudeTalkToFigma -- %USERPROFILE%\.bun\bin\bun.exe %USERPROFILE%\claude-talk-to-figma-mcp\dist\talk_to_figma_mcp\server.js
```

> **Note:** If the path `dist/talk_to_figma_mcp/server.js` doesn't exist, try `src/claude_mcp_server/index.ts`. The path varies by plugin version.

### Socket server won't start

- Verify Bun is installed: `bun --version` (or `~/.bun/bin/bun --version`)
- Check port 3055 is free:
  - macOS: `lsof -i :3055`
  - Windows: `netstat -aon | findstr :3055`
- If the port is in use, kill the process using it

### Figma plugin won't connect

- Verify the socket server is running (terminal open with `bun socket`)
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
- Verify Bun is accessible from the terminal

---

## Recommended Design Prompt

The plugin author shares a prompt for Claude to act as a UX/UI specialist when working with Figma. You can use it as a base and adapt it with your product, user, and goals context:

[prompt-ux-ui-specialist-en.md](https://github.com/arinspunk/claude-talk-to-figma-mcp/blob/main/prompts/prompt-ux-ui-specialist-en.md)

---

## Credits

- **Xúlio Zé** (Claude adaptation): [github.com/arinspunk](https://github.com/arinspunk)
- **Sonny Lazuardi** (original project): [github.com/sonnylazuardi](https://github.com/sonnylazuardi)
- Licence: MIT
