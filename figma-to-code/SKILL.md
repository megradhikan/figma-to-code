---
name: figma-to-code
description: Convert Figma designs into production-ready frontend code. Use this skill whenever the user shares a Figma URL, Figma screenshot, or Figma export and wants it turned into code. Trigger for phrases like "convert this Figma", "build this design", "code this mockup", "implement this UI from Figma", "turn this design into React/HTML/CSS", or any time a Figma link is present alongside a request to implement or build something.
---

# Figma to Code

Converts Figma designs into clean, production-ready frontend code. Input is a Figma URL (and a Figma access token). Output is React + Tailwind, React + CSS Modules, or HTML + CSS — chosen based on context.

---

## Step 1: Authenticate

The Figma REST API **always requires authentication** — there is no anonymous or public access tier, including for community files. Before fetching anything, obtain a token:

> "Please generate a Personal Access Token at **Figma → Settings → Security → Personal Access Tokens** and share it here. Do not paste it into a shared or public chat."

Use header: `X-Figma-Token: {token}`

If the API returns `DOCUMENT_NOT_FOUND`, the node ID is stale. If it returns `403`, the token lacks permission (org-level files may require an org token). Report the specific error to the user.

---

## Step 2: Parse the URL

Figma URLs come in several forms — extract the file key from any:

| URL form | Example |
|---|---|
| `/file/{KEY}/...` | `figma.com/file/abc123/My-Design` |
| `/design/{KEY}/...` | `figma.com/design/abc123/My-Design` |
| `/community/file/{KEY}/...` | `figma.com/community/file/abc123/...` |

Node ID is in the query param: `?node-id=2%3A10` → node `2:10`

---

## Step 3: Fetch the Design

**Always prefer targeted node fetches over full-file fetches.** Full-file fetches on large design systems (e.g. Material 3) will time out or return enormous payloads.

### If a node ID is in the URL:
```
GET https://api.figma.com/v1/files/{FILE_KEY}/nodes?ids={NODE_ID}&depth=2
```

### If no node ID (file-level URL):
```
GET https://api.figma.com/v1/files/{FILE_KEY}?depth=1
```
Inspect the top-level pages and frames. **Default to the first non-cover frame on page 1.** If there are multiple pages or more than ~5 top-level frames, ask the user which frame/page to target before fetching deeper.

---

## Step 4: Parse the Design

From the API response, extract for each node:

**Layout**
- `absoluteBoundingBox` → dimensions and position (note: child TEXT nodes may lack `size`; fall back to `absoluteBoundingBox`)
- Auto-layout: `layoutMode` (HORIZONTAL/VERTICAL), `itemSpacing`, `paddingTop/Right/Bottom/Left`, `primaryAxisAlignItems`, `counterAxisAlignItems`
- `constraints` (SCALE, LEFT_RIGHT, etc.) → responsive CSS behavior (see mapping table below)
- `clipsContent` → `overflow: hidden`

**Typography** (on TEXT nodes, from `style`)
- `fontFamily`, `fontSize`, `fontWeight`
- `lineHeightPx` — use directly as `line-height: {n}px` / convert to `rem`
  - If `lineHeightUnit` is `FONT_SIZE_%`: `line-height: {lineHeightPercent}%`
  - If `lineHeightUnit` is `INTRINSIC_%`: omit (browser default)
- `letterSpacing` + `letterSpacingUnit`:
  - If unit is `PIXELS`: `letter-spacing: {value}px`
  - If unit is `PERCENT`: `letter-spacing: {fontSize × value / 100}px`
- `textAlignHorizontal` → `text-align`

**Colors**
- Solid fill: `fills[n].color` → convert `{r,g,b,a}` (0–1 floats) to hex or rgba
- Gradient fill: `fills[n].gradientStops` + `gradientTransform` matrix → CSS `linear-gradient` (see references/gradient-transform.md)
- If a node has multiple fills, layer them as multiple `background` values (last fill = bottom layer)
- Node `opacity` → CSS `opacity`; fill `a` channel → rgba alpha. These compound — apply both.

**Effects**
- `DROP_SHADOW` → `box-shadow: {offsetX}px {offsetY}px {radius}px {spread}px rgba(...)`
- `INNER_SHADOW` → `box-shadow: inset ...`
- `LAYER_BLUR` → `filter: blur({radius}px)`
- `BACKGROUND_BLUR` → `backdrop-filter: blur({radius}px)`

**Components / Instances**
- `INSTANCE` nodes reference a master `COMPONENT`. Treat each unique component as a reusable function/class.
- Fetch master component data via `/v1/files/{key}/nodes?ids={componentId}` if needed for full props.
- Map `INSTANCE` overrides (text, fill) as props in generated components.

---

## Constraint → CSS Mapping

| Figma constraint | CSS equivalent |
|---|---|
| LEFT (horizontal) | `left: {x}px` (or default flow) |
| RIGHT | `right: {x}px` |
| LEFT_RIGHT | `left: {x}px; right: {x}px` (or `width: calc(100% - {x*2}px)`) |
| CENTER (horizontal) | `margin-left: auto; margin-right: auto` |
| SCALE | `width: {x/parentW * 100}%` |
| TOP / BOTTOM / TOP_BOTTOM / CENTER (vertical) | analogous vertical equivalents |

---

## Step 5: Choose Output Format

| Signal | Format |
|---|---|
| User mentions React, JSX, Next.js, component | React + Tailwind |
| User mentions CSS Modules, scoped styles | React + CSS Modules |
| User mentions plain HTML, static, no framework | HTML + CSS |
| Design-system file (token-heavy, many color/text styles) | Suggest CSS custom properties output (see Step 6d) |
| User requests multiple formats | Generate all in sequence, separated by `---` |
| No signal | React + Tailwind (default) |

---

## Step 6: Generate Code

### General principles

- **Best-effort fidelity**: use exact values from Figma data (px, hex, font stack). Where values are ambiguous, substitute the closest reasonable alternative and add a `// TODO:` comment.
- **Semantic HTML**: FRAMEs whose `name` matches `nav`, `header`, `footer`, `main`, `aside` → use the corresponding tag. All others → `<div>` unless content clearly signals otherwise (e.g. a list of items → `<ul>`).
- **Font stack**: If the Figma font isn't a web-safe font, add a Google Fonts import and fall back to the nearest generic family. Do NOT substitute `font-sans` (system-ui) silently — it will look wrong.
- **Responsive**: Add `max-w-screen-xl mx-auto` wrapper for frames ≥1200px wide. Add a mobile breakpoint if the frame is clearly desktop-only.
- **Convert px to rem**: divide by 16. Use rem for font sizes; px is acceptable for border-radius, box-shadow offsets, small gaps.

---

### 6a. React + Tailwind

```jsx
// ComponentName.jsx
// TODO: Add to your tailwind.config.js or import from Google Fonts:
// @import url('https://fonts.googleapis.com/css2?family=Roboto:wght@400;500&display=swap');

export default function ComponentName() {
  return (
    <section className="flex flex-col gap-6 p-10 bg-white max-w-screen-xl mx-auto">
      <h1 className="text-[2rem] font-medium leading-10 tracking-[0px] text-[#1C1C1C]"
          style={{ fontFamily: "'Roboto', sans-serif" }}>
        Heading
      </h1>
    </section>
  );
}
```

- Auto-layout → `flex`/`grid` + Tailwind spacing
- Non-standard sizes → Tailwind arbitrary values `text-[11px]`, `w-[160px]` (requires JIT mode, which is default in Tailwind v3+)
- Extend `theme.fontFamily` in `tailwind.config.js` for project-wide font — don't rely on `font-sans`

---

### 6b. React + CSS Modules

```jsx
// ComponentName.jsx
import styles from './ComponentName.module.css';

export default function ComponentName() {
  return <section className={styles.container}>...</section>;
}
```

```css
/* ComponentName.module.css */
@import url('https://fonts.googleapis.com/css2?family=Roboto:wght@400;500&display=swap');

.container {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
  padding: 2.5rem;
  background: #ffffff;
  max-width: 90rem; /* 1440px */
  margin: 0 auto;
  font-family: 'Roboto', sans-serif;
}
```

---

### 6c. HTML + CSS

Output as two files: `index.html` and `styles.css`. Include Google Fonts link tag in `<head>`. Use BEM class naming.

---

### 6d. Design Token Output (for design-system files)

When the Figma file is a design system (many named color/text styles), extract tokens as CSS custom properties instead of hardcoding values:

```css
:root {
  /* Colors */
  --color-primary: #6651CD;
  --color-secondary: #5D9CC0;

  /* Typography */
  --font-body: 'Roboto', sans-serif;
  --text-label-sm: 0.75rem;        /* 12px */
  --text-heading-lg: 2rem;         /* 32px */

  /* Spacing */
  --space-4: 1rem;
  --space-6: 1.5rem;
}
```

Then reference these in all generated CSS/Tailwind config. This is preferred over hardcoded hex for any file with Figma Styles or Variables defined.

---

## Step 7: Output Format

Always output:

1. **Summary** (2–3 lines): frame targeted, format chosen, fonts used, any substitutions
2. **The code** — complete and copy-paste ready
3. **TODOs** (end of response): unresolvable values — missing font, non-exportable asset, unclear interaction, gradient that needs manual adjustment

Example summary:
> Targeted: "Color System" frame (node 2:10, page 1). Output: React + Tailwind. Font: Roboto imported from Google Fonts. letterSpacing converted from PERCENT unit. No interactive states in design.
