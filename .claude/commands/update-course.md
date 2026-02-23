# Update course

Downloads the latest course updates from GitHub without touching the student's work.

## What to update and what to protect

**Update (course files):**
- `.claude/` — sprint scripts and instructor agent
- `materials/` — templates and resources
- `NodRoom/company-context/` — case study context
- `NodRoom/user-interviews/` — interviews
- `README.md` — course overview

**Never touch:**
- `NodRoom/outputs/` — all student work

## Process

ACTION: Before running anything, explain to the student:

> I'm going to pull the latest course updates. Your work in `NodRoom/outputs/` won't be touched. Cursor will ask for permission to run a command — select "Allow".

ACTION: Run in Bash (as a single block):

    # Initialise git if not already set up
    git rev-parse --git-dir 2>/dev/null || git init

    # Add remote if not configured
    git remote get-url origin 2>/dev/null || git remote add origin https://github.com/LuixNgl/design-with-ai.git

    # Fetch latest changes (shallow clone — faster, no full history needed)
    git fetch --depth 1 origin

    # Apply updates — never touches outputs/
    git checkout FETCH_HEAD -- .claude/ materials/ NodRoom/company-context/ NodRoom/user-interviews/ README.md 2>/dev/null; echo "DONE"

ACTION: Confirm the result:

> Done. Sprint scripts and course materials are up to date. Your work in `NodRoom/outputs/` is untouched.
>
> If you were mid-sprint, you can pick up exactly where you left off.

[If there are errors, help the student fix them before continuing:]
- **No connection:** Ask them to check their network and try again
- **git not installed:** Point them to git-scm.com (or on Mac: `xcode-select --install`)
- **Permission denied:** Check the course folder isn't set to read-only
