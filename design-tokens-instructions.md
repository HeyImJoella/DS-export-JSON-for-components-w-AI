# Design Tokens — Styling Instructions for Claude

> **Purpose**: This document instructs Claude on how to apply design tokens when building UI components or interfaces. Follow these rules strictly. Do not invent values. Always derive styling from the tokens file provided by the user.

---

## 1. Core Rule: Tokens First, Always

**Before writing a single line of CSS or inline style:**

1. **Read the tokens file** the user has provided (e.g. `tokens.json`, `tokens.css`, `design-tokens.ts`, `variables.css`, or similar).
2. **Map every visual property** — color, spacing, radius, shadow, typography, iconography — to a token that already exists.
3. **If a needed token does not exist**, stop and ask the user before proceeding. Never invent a value.

> ❌ `color: #3B82F6` — not allowed if not in tokens  
> ✅ `color: var(--color-primary-500)` — only if that variable exists in the tokens file

---

## 2. Reading the Tokens File

When the user provides a tokens file, parse it completely before generating any output. Identify and catalog:

| Category | What to look for |
|----------|-----------------|
| **Colors** | Primitives, semantic aliases (e.g. `--color-text-primary`, `--color-bg-surface`) |
| **Typography** | Font families, font sizes, line heights, font weights, letter spacing |
| **Spacing** | Scale steps (e.g. `--space-4`, `--space-8`) |
| **Border radius** | Scale steps or named tokens (e.g. `--radius-md`) |
| **Shadows** | Named elevations (e.g. `--shadow-sm`, `--shadow-card`) |
| **Icons** | Icon set name, size tokens, any stroke/fill tokens |
| **Breakpoints** | Responsive breakpoint values |
| **Transitions** | Duration and easing tokens |

---

## 3. Typography

### 3.1 — Font Family Import

If the tokens file defines a `font-family` token that references a custom or Google Font (e.g. `"font-family-sans": "Inter"` or `"Playfair Display"`), **always generate the corresponding `@import` or `<link>` at the top of the output** so the font actually loads.

**For Google Fonts — generate in CSS:**
```css
@import url('https://fonts.googleapis.com/css2?family=Font+Name:wght@400;500;700&display=swap');
```

**For Google Fonts — generate in HTML `<head>`:**
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Font+Name:ital,wght@0,400;0,700;1,400&display=swap" rel="stylesheet">
```

**Rules:**
- Include all weights that are referenced by tokens (e.g. if `font-weight-heading` = `700`, include weight `700`).
- Include italic variants only if italic tokens exist.
- Always add `&display=swap` to prevent FOIT.
- If the font is a self-hosted variable font, ask the user for the font file path before generating `@font-face`.

### 3.2 — Typography Token Application

Map every text element to a typography token. Never hardcode sizes or weights.

```css
/* ✅ Correct */
h1 {
  font-family: var(--font-family-display);
  font-size: var(--font-size-4xl);
  font-weight: var(--font-weight-bold);
  line-height: var(--line-height-tight);
  letter-spacing: var(--letter-spacing-tight);
}

/* ❌ Never do this */
h1 {
  font-family: 'Inter', sans-serif;
  font-size: 36px;
  font-weight: 700;
}
```

---

## 4. Iconography

### 4.1 — Identify the Icon System

Check the tokens file for an icon system reference. Common patterns:

- A token like `"icon-set": "lucide"` or `"icon-set": "heroicons"` or `"icon-set": "phosphor"`
- Icon size tokens like `--icon-size-sm`, `--icon-size-md`, `--icon-size-lg`
- Icon color tokens like `--icon-color-default`, `--icon-color-muted`
- Icon stroke-width tokens like `--icon-stroke-width`

### 4.2 — Use the Correct Icon Library

Match the icon system defined in tokens. Do not use a different library.

| Token value | Import |
|---|---|
| `lucide` | `import { IconName } from 'lucide-react'` |
| `heroicons` | `import { IconNameIcon } from '@heroicons/react/24/outline'` |
| `phosphor` | `import { IconName } from '@phosphor-icons/react'` |
| `tabler` | `import { TablerIconName } from '@tabler/icons-react'` |

### 4.3 — Apply Icon Size and Color from Tokens

```jsx
// ✅ Correct
<ChevronRight
  size={`var(--icon-size-md)`}
  color={`var(--icon-color-default)`}
  strokeWidth={`var(--icon-stroke-width)`}
/>
```

If no icon-specific tokens exist for size/color, fall back to the spacing and color tokens that semantically fit — and document the assumption in a comment.

---

## 5. Using Variables — Strict Rules

### 5.1 — Only Use Defined Variables

Before using any CSS custom property or token reference, verify it exists in the tokens file.

```
BEFORE using var(--color-surface-secondary):
  → Does "--color-surface-secondary" appear in the tokens file? 
  → YES: use it.
  → NO: stop and ask the user.
```

### 5.2 — Ask Before Inventing

If a visual requirement cannot be satisfied by an existing token, **ask the user**:

> *"I need a value for [X] (e.g. a disabled state background color), but I don't see a token for this in your file. Should I use `--color-neutral-200` as a fallback, or would you like to define a new token for this?"*

Do not silently approximate. Do not use magic numbers. Do not alias tokens that don't exist.

### 5.3 — Semantic Over Primitive

When both a primitive and a semantic alias exist, always prefer the semantic alias:

```css
/* ❌ Primitive — avoid when semantic exists */
background: var(--color-blue-500);

/* ✅ Semantic — preferred */
background: var(--color-action-primary);
```

---

## 6. Tokens File Formats — Parsing Guide

Claude should handle the following token file formats:

### CSS Custom Properties
```css
:root {
  --color-primary: #1D4ED8;
  --font-size-base: 1rem;
}
```
→ Use as-is with `var(--token-name)`.

### JSON (Design Tokens Community Group / Style Dictionary)
```json
{
  "color": {
    "primary": { "value": "#1D4ED8" }
  }
}
```
→ Transform to CSS variables: `--color-primary: #1D4ED8` or use the path as the variable name.

### TypeScript / JS Object
```ts
export const tokens = {
  colorPrimary: '#1D4ED8',
  fontSizeBase: '1rem',
}
```
→ Reference by object key; if generating CSS, derive variable names from the keys (camelCase → kebab-case).

### Figma Tokens / Tokens Studio JSON
```json
{
  "global": {
    "color": {
      "primary": { "value": "{palette.blue.500}", "type": "color" }
    }
  }
}
```
→ Resolve references (e.g. `{palette.blue.500}` → look up `palette.blue.500` in the same file).

---

## 7. Workflow Checklist

Before generating any component or interface, run through this checklist:

- [ ] Tokens file has been read and parsed completely
- [ ] Font families identified → `@import` or `<link>` generated with correct weights
- [ ] Icon library identified → correct library imported
- [ ] Every color value maps to an existing token
- [ ] Every spacing value maps to an existing token
- [ ] Every font size / weight / family maps to an existing token
- [ ] No hardcoded values (px, hex, named colors) unless they are inside the token definitions themselves
- [ ] Where tokens are missing → user has been asked before proceeding

---

## 8. What to Do When a Tokens File Is Not Provided

If the user asks for a component or UI but **has not shared a tokens file**:

1. Ask the user to share their tokens file first.
2. If the user explicitly says to proceed without one, apply the `frontend-design` skill guidelines for aesthetic direction.
3. Define a local `:root {}` block with clearly named custom properties and document that these are placeholders to be replaced by real tokens.

> *"I don't see a tokens file in this conversation. Could you share your `tokens.css`, `tokens.json`, or equivalent? I'll map all styling to your existing variables. If you'd like me to proceed without one, I can scaffold a token structure as a starting point."*

---

## 9. Examples

### ✅ Correct component output (tokens applied)

```css
@import url('https://fonts.googleapis.com/css2?family=Sora:wght@400;600;700&display=swap');

.card {
  background: var(--color-surface-card);
  border: 1px solid var(--color-border-subtle);
  border-radius: var(--radius-lg);
  padding: var(--space-6);
  box-shadow: var(--shadow-md);
  font-family: var(--font-family-sans);
  color: var(--color-text-primary);
}

.card__title {
  font-size: var(--font-size-xl);
  font-weight: var(--font-weight-semibold);
  line-height: var(--line-height-snug);
}
```

### ❌ Incorrect component output (hardcoded values)

```css
/* Missing font import */
.card {
  background: #ffffff;       /* ❌ hardcoded */
  border: 1px solid #e5e7eb; /* ❌ hardcoded */
  border-radius: 12px;       /* ❌ hardcoded */
  padding: 24px;             /* ❌ hardcoded */
  font-family: 'Sora', sans-serif; /* ❌ hardcoded, also font not imported */
}
```

---

*Last updated: March 2026 · Maintained by design system team*
