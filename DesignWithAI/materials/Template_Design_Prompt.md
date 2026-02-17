# Template: The Ultimate Design Prompt

This document is a reusable template for generating high-quality UI design prompts for any project. Use it to structure your thinking before asking anything of the AI.

> "80% of the success of an AI-generated design depends on the quality of the context you provide."

---

## 1. Project Definition (Your Inputs)

*Fill in these sections with information specific to your current challenge.*

### Context and Problem
*What are we building and why? (Max 2 sentences)*
> [Write here...]

### Target User (Persona)
*Who is this for? What's their pain?*
> [Write here...]

### Research Insights
*What did we learn from interviews and competitive analysis?*
> [Interview synthesis summary...]
> [Competitive analysis summary...]

### MVP Scope
*Which screens or flows are we designing today? (Be specific)*
1.  [Screen 1...]
2.  [Screen 2...]
3.  [Screen 3...]

### Art Direction (Vibe)
*What emotions should it convey? (e.g. Trust, speed, calm, energy)*
*   **Style:** [e.g. Clean, Brutalist, Glassmorphism...]
*   **Base colour:** [e.g. Indigo blue, forest green...]
*   **Secondary palette:** [Supporting colours...]
*   **References:** [Any websites for inspiration]

---

## 2. Technical Requirements for html.to.design

*These requirements ensure the generated HTML imports correctly into Figma.*

### Mandatory Specifications

1.  **Pixel Perfect:**
    *   Precise alignment of all elements
    *   No decimals in measurements (use whole numbers)
    *   Visual consistency throughout the design

2.  **Single Device (no responsive):**
    *   Design only for the chosen device — don't include breakpoints for other sizes
    *   **Desktop:** Root container of 1440px wide
    *   **Mobile:** Root container of 390px wide (iPhone 14/15)
    *   The HTML must have a root element (`body` or main container) with the fixed width of the chosen device

3.  **Base-8 System:**
    *   All spacing in multiples of 8: 8, 16, 24, 32, 40, 48, 56, 64px
    *   Margins, paddings, gaps following the system
    *   Icon sizes: 16, 24, 32, 48px

4.  **Light + Dark Mode:**
    *   Include styles for both modes (light and dark)
    *   Use `prefers-color-scheme` so both modes work based on OS preference (useful for browser preview)
    *   Also include support for classes on `<html>` (`html.light`, `html.dark`) that override the media query when present — this lets you control which mode gets imported to Figma
    *   CSS variables for colours that change between modes
    *   Contrast verified in both modes

5.  **Accessibility (WCAG 2.1 AA + EN 301 549):**
    *   Minimum contrast ratio 4.5:1 for normal text
    *   Minimum contrast ratio 3:1 for large text and UI elements
    *   Minimum touch targets of 44x44px
    *   Visible focus states
    *   Correct heading hierarchy (h1, h2, h3...)

6.  **Tokenised CSS Variables:**
    *   Colours as variables: `--color-primary-500`, `--color-surface-bg`
    *   Spacing as variables: `--space-xs`, `--space-sm`, `--space-md`
    *   Typography as variables: `--font-size-body`, `--font-weight-bold`
    *   Shadows as variables: `--shadow-sm`, `--shadow-md`

7.  **Semantic HTML:**
    *   Correct tag usage: `<header>`, `<main>`, `<nav>`, `<section>`, `<article>`
    *   Buttons as `<button>`, links as `<a>`
    *   Forms with `<label>` associated to inputs
    *   ARIA roles where necessary

### Recommended Typography
*   **Primary font:** Inter (available on Google Fonts and Figma)
*   **Base size:** 16px for body text
*   **Type scale:** 12, 14, 16, 18, 20, 24, 32, 40, 48px

---

## 3. AI Instructions (The Prompt)

*Once the top section is filled in, copy THIS ENTIRE FILE (or the combined section) and paste it into your AI chat. The rules below are your "quality assurance".*

***

**ACT AS:** Senior Product Designer specialising in Design Systems and Accessibility.

**YOUR TASK:**
Generate HTML + CSS code representing the UI design for the screens listed in the **MVP Scope**. This HTML will be converted to Figma using the html.to.design plugin.

**EXECUTION RULES (NON-NEGOTIABLE):**

1.  **Output:**
    *   Generate HTML files with embedded CSS or in a separate file
    *   The HTML must be valid, semantic, and accessible
    *   Include all CSS variables defined in the technical requirements section

2.  **Technical Design System (Pixel Perfect):**
    *   **Spatial Grid:** Strictly use a **Base 8** system (margins and paddings of 8, 16, 24, 32, 40, 48px...).
    *   **Typography:** Readable scale (16px as base body text size). Use modern sans-serif fonts (Inter, Roboto, SF Pro).
    *   **Colour:** Generate and use **semantic CSS Variables** (e.g. `--color-primary-500`, `--color-surface-bg`, `--color-text-primary`) instead of hardcoded hex values.
    *   **Structure:** Use flexbox and grid for layouts. Name classes descriptively.

3.  **Accessibility (A11y):**
    *   Strictly comply with **WCAG 2.1 Level AA** and **EN 301 549**.
    *   Verify contrast ratios (minimum 4.5:1 for normal text).
    *   Minimum touch targets of 44x44px.
    *   Visible and consistent focus states.

4.  **Mode Variants:**
    *   Include styles for **Light Mode** (default) and **Dark Mode**.
    *   Use `prefers-color-scheme` to switch based on system preference.
    *   Also include support for classes on `<html>` (`html.light`, `html.dark`) that override the media query when present.

5.  **Hover States:**
    *   Include `:hover` states on buttons and interactive elements (links, clickable cards).
    *   This allows html.to.design to generate components with hover variants in Figma automatically.

**AESTHETIC CRITERIA (WOW FACTOR):**
*   We want a visually striking result, Dribbble/Behance portfolio level but functional.
*   Use whitespace generously.
*   Apply soft, subtle shadows (elevation) for depth.
*   Avoid the "wireframe" or "generic corporate template" look. The design should have personality.

**EXPECTED OUTPUT:**
Generate 3 design options with different styles, all meeting the technical requirements. Each option should have:
1. Complete, functional HTML file
2. Descriptive style name (e.g. "Clean Minimal", "Bold & Modern")
3. Brief description of the design decisions

---

## 4. Notes on html.to.design

### What the plugin does (with recommended settings)
- Converts HTML/CSS to Figma frames and layers
- Applies **auto-layout** automatically (based on HTML flexbox/grid)
- Creates **Figma variables and styles** from CSS values (colours, typography, spacing) — but with generic naming, doesn't preserve CSS variable names
- Reuses existing local styles in the Figma file (avoids duplicates)
- Assigns **descriptive layer names** based on HTML classes
- Generates **components** with hover variants (from `:hover`) and for icons
- Converts `<a>` links to elements with **hyperlinks** in Figma

### Known plugin limitations
- Only imports **one colour mode** (whichever is active in the HTML) — that's why we include class support to override the media query
- **Variable names** may be generic (value-based, not semantic)
- Some **imported values** may be computed (decimals, layout values)
- Doesn't create a **complete Design System** (master components with all variants, documentation)
- Doesn't connect instances to master components

### Post-import work in Figma
After importing with html.to.design, you'll need to:
1. Rename variables following a semantic token convention
2. Convert repeated elements into **Design System components**
3. Create additional **component variants** (disabled, active, focus, etc.)
4. Clean up computed values (decimals, non-standard spacing)
5. Organise the Design System (component pages, documentation)
