# figma-to-code

A Claude Code skill that converts Figma designs into clean, production-ready frontend code — directly from a Figma URL.

---

## What it does

Point it at any Figma frame. It fetches the design via the Figma REST API, parses the full node tree (layout, typography, colors, spacing, effects, components), and generates complete, copy-paste-ready code in your choice of:

- **React + Tailwind** (default)
- **React + CSS Modules**
- **HTML + CSS**
- **CSS design tokens** — for design-system files with named styles/variables

---

## Quick start

1. Install the skill into Claude Code
2. Get a Figma Personal Access Token: **Figma → Settings → Security → Personal Access Tokens**
3. Share a Figma URL and your token with Claude

```
Convert this Figma frame to React + Tailwind:
https://www.figma.com/design/abc123/My-App?node-id=2%3A10

My token: figd_xxxxxxxxxxxx
```

Claude handles the rest.

---

## What gets extracted

| Design property | How it's handled |
|---|---|
| Auto-layout (horizontal / vertical) | → `flex` row or column with exact `gap` and `padding` |
| Fixed / hug / fill sizing | → explicit `px`, `fit-content`, or `flex: 1` |
| Constraints (SCALE, LEFT_RIGHT, CENTER) | → `%` widths, `calc()`, or `margin: auto` |
| Typography | Font family, size (px→rem), weight, line-height, letter-spacing (with unit conversion for Figma's PERCENT unit) |
| Solid fills | → hex or `rgba()` |
| Gradient fills | → CSS `linear-gradient` with angle derived from Figma's transform matrix |
| Multiple fills | → layered `background` values |
| Node opacity + fill alpha | → both applied; compounding noted |
| Drop shadow / inner shadow | → `box-shadow` |
| Background blur / layer blur | → `backdrop-filter` / `filter` |
| Corner radius | → `border-radius` |
| Clip content | → `overflow: hidden` |
| Component instances | → reusable React components; master fetched and overrides mapped as props |

---

## Supported Figma URL formats

All of these work:

```
https://www.figma.com/file/{KEY}/Title
https://www.figma.com/design/{KEY}/Title
https://www.figma.com/community/file/{KEY}/Title
https://www.figma.com/file/{KEY}/Title?node-id=2%3A10
```

If no node ID is in the URL and the file has multiple pages or frames, Claude will ask which frame to target before fetching.

---

## Output example

**Input:** A Material 3 color swatch frame with Roboto typography, gradient fills, and component instances.

**React + Tailwind output:**
```jsx
// ColorSystem.jsx
// TODO: extend tailwind.config.js with Roboto, or add Google Fonts import

export default function ColorSystem() {
  return (
    <section
      className="flex flex-col gap-6 p-10 bg-white max-w-screen-xl mx-auto"
      style={{ fontFamily: "'Roboto', sans-serif" }}
    >
      <h1 className="text-[2rem] font-medium leading-10 tracking-[0.5px] text-[#1C1C1C] m-0">
        Material 3 Color System
      </h1>
      <div
        className="opacity-85 shadow-[0px_2px_4px_0px_rgba(0,0,0,0.12)] backdrop-blur-sm"
        style={{
          width: '13.89%',
          height: '60px',
          background: 'linear-gradient(45deg, #664CCC 0%, rgba(51,153,230,0.50) 100%), #F2F2F2',
        }}
      />
    </section>
  );
}
```

**Design token output** (for design-system files):
```css
:root {
  --color-primary: #6551CD;
  --color-secondary: #5D9CC0;
  --text-heading-lg-size: 2rem;
  --text-heading-lg-lh: 2.5rem;
  --shadow-sm: 0px 2px 4px 0px rgba(0, 0, 0, 0.12);
}
```

---

## Authentication

The Figma REST API requires authentication for **all requests** — including community files. There is no anonymous access tier.

Generate a Personal Access Token at **Figma → Settings → Security → Personal Access Tokens**.

> **Note:** Don't paste your token into a shared or public chat.

If the API returns `DOCUMENT_NOT_FOUND`, the node ID is stale. If it returns `403`, the file may require an org-level token.

---

## Skill file

The skill lives in [`figma-to-code/SKILL.md`](figma-to-code/SKILL.md). It follows the [Claude Code skill format](https://docs.anthropic.com/en/docs/claude-code/skills).

---

## License

MIT
