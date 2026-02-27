# Design with AI

A free, hands-on course for **Product Designers** who want to integrate AI into their workflow. Built for designers — no coding required.

Learn to synthesise research, run competitive analysis, create design briefs, and generate visual proposals in Figma — all directed by you, executed with AI.

> 🇪🇸 **También disponible en español:** [github.com/LuixNgl/disena-con-ia](https://github.com/LuixNgl/disena-con-ia)
>
> The course is run by Claude, an AI that can interact in any language. The documentation and course materials, however, are available in English or Spanish.

---

## What you'll learn

| Sprint | Content | Duration |
|--------|---------|----------|
| **1.1** | Welcome to the project | ~15 min |
| **1.2** | Research synthesis | ~15 min |
| **1.3** | Competitive analysis from the terminal | ~15 min |
| **1.4** | Creating a professional design brief | ~20 min |
| **2.1** | Generate design proposals and bring them to Figma | ~30–40 min |
| **2.2** | Connect Claude to Figma in real time | ~40–50 min |
| **2.3** | AI tools ecosystem for design | ~20 min |
| **Bonus** | Build your own AI agent | ~30 min |

**Total duration:** ~3 hours

---

## Requirements

- **Claude Pro account** (or higher) — [claude.ai](https://claude.ai) (~$20/month)
- **Cursor** — [cursor.com](https://cursor.com) (free)
- **Figma** — [figma.com](https://figma.com) (free or paid)
- **Disk space:** At least 2 GB free

---

## Installation

The whole setup takes about 15 minutes. You just need to copy and paste a few commands — no coding required.

> **If you already have some of these steps done** (Cursor installed, Claude account active, etc.), note that we won't be using the Claude Desktop app or Cursor's chat panel, but the **terminal** inside Cursor. This is explained in the steps below, so go through each one and do the confirmation step.

### 1. Claude account

You need a **Claude Pro** account (or higher) at [claude.ai](https://claude.ai). The Pro plan costs around $20/month and includes access to Claude Code, which is what we use throughout the course.

**Note:** You don't need the Claude Desktop app. If you have it installed, no problem — we just won't use it. The course runs from Cursor's terminal.

### 2. Download the course

1. [**Download the course (ZIP)**](https://github.com/LuixNgl/design-with-ai/archive/refs/heads/main.zip)
2. Unzip to a local folder (for example, your desktop)

> **Important:** If you move the course to a different location, move the **entire folder**. It contains hidden files the course needs to work (the `.claude` folder). Don't drag individual files.

### 3. Install Cursor and open the project

1. Download Cursor from [cursor.com](https://cursor.com)
2. Install following the setup wizard
3. Open Cursor
4. Use **Open Project** or go to **File** → **Open Folder** → select the course folder you just unzipped

> Some versions of Cursor show **Open Project** instead of **Open Folder**.

### 4. Install Claude Code

Open the terminal in Cursor: **View** → **Terminal**. A panel will open at the bottom.

> **Important:** We'll use Cursor's **terminal** throughout the course, not Cursor's chat panel (right side). Claude Code works in the terminal, can connect to external tools like Figma, run custom commands (like the `/sprint` commands in this course), and uses your Claude subscription without needing a Cursor one.

Copy and paste this command into the terminal and press Enter:

**Mac / Linux:**
```
curl -fsSL https://claude.ai/install.sh | bash
```

**Windows (PowerShell):**
```
irm https://claude.ai/install.ps1 | iex
```

**If the command above doesn't work** (Mac, Linux and Windows), you can install Claude Code via npm. If you don't have npm installed, install it first from Cursor's terminal:

*Mac / Linux:*
```
curl -fsSL https://nodejs.org/install.sh | bash
```

*Windows:*
```
winget install -e --id OpenJS.NodeJS.LTS
```

> If you see the error "winget: command not found", download Node.js manually from [nodejs.org](https://nodejs.org) — click the **LTS** button and follow the setup wizard with default values.

When done, close Cursor completely and reopen it. Then open the terminal (**View** → **Terminal**) and continue with the command below.

With npm installed, run:
```
npm install -g @anthropic-ai/claude-code
```

When done, type `exit` to restart the terminal so it recognises the new command.

To verify the installation, type:

```
claude --version
```

If you see a version number, you're good to go.

### 5. Connect your account

Type `claude` in the terminal and press Enter.

The first time, it'll ask you to connect your account:

> If it doesn't ask and/or you see the message **"credit balance too low"**, type `/login` in the terminal to connect manually. Check your Claude Pro subscription is active at [claude.ai/settings](https://claude.ai/settings).

1. Select **"Claude account with subscription"**
2. A browser window will open for authentication — sign in with your Claude account
3. Come back to Cursor — Claude Code is ready

If it asks about text style preferences, pick whichever you like (it doesn't affect the course).

### 6. Start the course

Everything is set up. From here, work 100% from Cursor's terminal. Type:

```
/sprint-1-1
```

And the first lesson begins. Claude will guide you from here.

---

## The project

You'll be working on **NodRoom**, a B2B video meeting platform with AI-powered meeting management. Your role is Product Designer, with full autonomy over the meeting experience redesign.

### Folders

```
NodRoom/                    → The project you'll work on
├── company-context/        → Company and product info
├── user-interviews/        → Research with potential users
└── outputs/                → Your work goes here

materials/                  → Reusable templates and resources
```

---

## Help

If you get stuck or have questions during the course, ask Claude directly in Cursor's terminal — it's there to help.

**To pick up where you left off**, type `claude --continue` in the terminal. If you need to choose a specific previous conversation, type `claude` and then `/resume`.

---

## Credits

Created by [Luis Nagel](https://www.linkedin.com/in/luisnagel/)

### Acknowledgements

- Inspired by the methodology of [Claude Code for Everyone](https://ccforeveryone.com) by [Carl Vellotti](https://www.linkedin.com/in/carlvellotti/)
- Plugin [claude-talk-to-figma-mcp](https://github.com/arinspunk/claude-talk-to-figma-mcp) by [Xúlio Zé](https://www.linkedin.com/in/xulioze/) (adaptation for Claude) and [Sonny Lazuardi](https://www.linkedin.com/in/sonnylazuardi/) (original project)

---

## Licence

This course is distributed under [Creative Commons BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/).

You are free to share it under these conditions:
- **Attribution:** Credit the author, Luis Nagel ([LinkedIn](https://www.linkedin.com/in/luisnagel/))
- **Non-commercial:** Commercial use or profit is not permitted
- **No derivatives:** Modifying, transforming, or creating derivative works is not permitted

## Disclaimer

This course is a personal and independent project. There is no commercial relationship, affiliation, or sponsorship with the companies, tools, or authors mentioned (Anthropic/Claude, Figma, Cursor, Carl Vellotti, or any other). The author is not responsible for the use, availability, or changes in third-party tools used.
