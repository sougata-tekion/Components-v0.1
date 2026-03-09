# Arcade Design System Guidelines

This document outlines the project structure, typography, and color tokens defined in the Arcade Design System. Use these guidelines to ensure consistency across the application.

## 0. Project Structure

```
Components v0.1/
├── assets/
│   ├── css/
│   │   ├── tokens/              ← Design tokens (3-layer architecture)
│   │   │   ├── primitives.css   ← Layer 1: raw values + non-color/typo aliases
│   │   │   ├── colors.css       ← Layer 2: semantic color tokens
│   │   │   ├── typography.css   ← Layer 2: font faces + typographic scale
│   │   │   └── components.css   ← Layer 3: per-component tokens (commented out)
│   │   ├── components/          ← Component-specific styles
│   │   │   ├── button-base.css
│   │   │   ├── button-standard.css
│   │   │   ├── button-dropdown.css
│   │   │   ├── button-split.css
│   │   │   ├── button-link.css
│   │   │   ├── button-destructive.css
│   │   │   ├── button-icon.css
│   │   │   ├── button-group.css
│   │   │   ├── checkbox.css
│   │   │   ├── radio.css
│   │   │   ├── badge.css
│   │   │   ├── icon-placeholder.css
│   │   │   └── lozenge.css
│   │   └── scaffolding/         ← Showcase page layout styles
│   │       └── showcase.css
│   ├── fonts/                   ← Font files
│   └── js/                      ← Scripts (future)
├── components/                  ← HTML showcase pages (no CSS here)
│   ├── button-standard.html
│   ├── ...
│   └── lozenge.html
├── output.html                  ← Token visual reference page
├── guideline.md                 ← This file
└── instructions.md              ← Implementation playbook
```

### Where things live

| What | Where | Notes |
|------|-------|-------|
| Primitive tokens | `assets/css/tokens/primitives.css` | Layer 1: raw hex values, spacing, heights, radius, shadows, etc. |
| Color tokens | `assets/css/tokens/colors.css` | Layer 2: semantic colors + compat aliases + deprecated old names |
| Typography tokens | `assets/css/tokens/typography.css` | Layer 2: font faces, font-size/weight/line-height aliases, typographic scale |
| Component tokens | `assets/css/tokens/components.css` | Layer 3: per-component token assignments (currently commented out) |
| Component styles | `assets/css/components/` | One file per component, uses tokens only |
| Showcase scaffolding | `assets/css/scaffolding/showcase.css` | Layout, grids, headers for showcase pages |
| Showcase HTML pages | `components/` | HTML only — all CSS is external |
| Fonts | `assets/fonts/` | Font files loaded by typography tokens |

### Token usage rule — one file per concern

Every value in component CSS must come from a token. The file to use depends on the property type:

| Property type | Token file | Token family |
|---|---|---|
| All colors | `colors.css` | `--color-*` |
| Font family, size, weight, line-height | `typography.css` | `--font-family`, `--text-*`, `--font-weight-*` |
| Spacing, padding, gap | `primitives.css` | `--space-*`, `--gap-*` |
| Element heights, min-width | `primitives.css` | `--height-*` |
| Border radius | `primitives.css` | `--radius-*` |
| Border width | `primitives.css` | `--border-width-*` |
| Icon / SVG dimensions | `primitives.css` | `--size-icon-*` |
| Transitions / easing | `primitives.css` | `--transition-*`, `--ease-*` |
| Letter spacing | `primitives.css` | `--letter-spacing-*` |

> **If no primitive matches, keep the value hardcoded and add a comment** (e.g., `padding: 0 6px; /* no 6px spacing primitive */`). Never silently leave a magic number.

### Adding a new component

1. Create `assets/css/components/<component-name>.css` with the component styles.
2. Create `components/<component-name>.html` as the showcase page.
3. In the HTML `<head>`, link these stylesheets (in order):
    ```html
    <link rel="stylesheet" href="../assets/css/tokens/primitives.css">
    <link rel="stylesheet" href="../assets/css/tokens/colors.css">
    <link rel="stylesheet" href="../assets/css/tokens/typography.css">
    <link rel="stylesheet" href="../assets/css/scaffolding/showcase.css">
    <link rel="stylesheet" href="../assets/css/components/<component-name>.css">
    ```
4. Use scaffolding classes from `showcase.css` for the page layout (`.showcase-container`, `.variant-grid`, `.grid-header`, `.row-label`, etc.).
5. **Do not** add `<style>` blocks in the HTML — all styles belong in external CSS files.
6. Add a nav entry in `index.html` under the appropriate group (`Buttons`, `Form Controls`, `Data Display`, etc.). Insert alphabetically within the group:
    ```html
    <button class="nav-item nav-item--indented" data-src="components/<component-name>.html">Component Name</button>
    ```
    If no existing group fits, create a new `<div class="nav-group-label">` section for it.

### Icon usage rule — always use icon-placeholder

**Every icon in every component** must be wrapped in the icon-placeholder component. Never use bare `<svg>` or `<img>` elements directly inside components.

| Step | Action |
|---|---|
| 1. Identify the variant | Check the Figma node — the icon-placeholder variant is marked on the component (01 Basic, 02 Filled, 03 Numeric). |
| 2. Choose the size class | Match the Figma icon dimensions to an icon-placeholder size class (xs/sm/md/lg for Basic). If no match, omit the size class and set dimensions from the component CSS. |
| 3. Use inline `<svg>` for colour-adaptive icons | Use inline `<svg>` with `fill="currentColor"` inside the `.icon-placeholder` wrapper. The icon inherits the parent's `color` property (set via color tokens). Use `<img>` only when the icon is always one fixed colour. |
| 4. Never use `filter` or hardcoded fills | Colour must come from CSS color tokens via `currentColor` inheritance — never from `filter: brightness(0) invert(1)` or hardcoded hex fills. |
| 5. Link the stylesheet | Add `<link rel="stylesheet" href="../assets/css/components/icon-placeholder.css">` in the showcase page `<head>`, before the component CSS. |

**HTML pattern (colour-adaptive):**
```html
<span class="icon-placeholder icon-placeholder-sm">
    <svg viewBox="0 0 16 16" fill="none"><path d="…" fill="currentColor"/></svg>
</span>
```

**HTML pattern (fixed-colour):**
```html
<span class="icon-placeholder icon-placeholder-sm">
    <img src="../assets/images/icons/IconName.svg" alt="description">
</span>
```

> **Rule:** If you find a bare `<svg>` or `<img>` icon inside a component that is not wrapped in `.icon-placeholder`, refactor it.

### Icon display size in icon-only buttons

Icon-only buttons (`.btn-icon`) have a specific icon display size per button size. The icon does **not** fill the button container — check the Figma "Icon Size" wrapper for the actual value.

| Button size | Button dimensions | Icon display size | Token |
|-------------|------------------|-------------------|-------|
| Medium (`.btn-icon.btn-md`) | 32 × 32px | **24 × 24px** | `--size-icon-xl` |
| Small (`.btn-icon.btn-sm`) | 24 × 24px | **16 × 16px** | `--size-icon-md` (base default) |
| XSmall (`.btn-icon.btn-xs`) | 16 × 16px | **16 × 16px** | `--size-icon-md` (base default) |

> **Key rule:** Small and XSmall share the same 16px icon display size. Only the container changes. Medium needs an explicit CSS override (in `button-icon.css`) because the base `.btn svg` rule only provides 16px.

> **viewBox vs display size:** The SVG `viewBox` attribute defines the coordinate space of the path data (e.g., `0 0 24 24`). The CSS `width`/`height` on the SVG element controls the rendered display size. These are independent — never change `viewBox` to match the display size.

---

## ⚠️ Figma-to-CSS Token Naming (Read This First)

The Figma design file uses an **older token naming convention**. The CSS codebase uses **newer semantic names**. When implementing components from Figma, always translate to the modern CSS names.

### The Rule

> **Figma token names are for reading. CSS semantic tokens are for writing.**
>
> Read the design intent from Figma, but always write code using the correct semantic token from the appropriate file:
> - **Colors** → `--color-*` from `colors.css`
> - **Typography** → `--font-family`, `--text-*`, `--font-weight-*` from `typography.css`
> - **Everything else** (spacing, height, radius, borders, transitions…) → semantic aliases from `primitives.css`

### How the Layers Work

```
Figma (legacy names)          CSS Compat Aliases           CSS Semantic Tokens (USE THESE)
─────────────────────         ──────────────────           ───────────────────────────────
bg-primary              →     --bg-primary            →    --color-bg-primary
border-dark             →     --border-dark           →    --color-border-dark
bg-negative             →     --bg-negative           →    --color-negative-bg
support-bg1             →     --support-bg1           →    --color-support-bg-1
heading/1               →     --heading-1-*           →    --text-heading-1-*
paragraph/medium        →     --paragraph-medium-*    →    --text-paragraph-base-*
label/medium            →     --label-medium-*        →    --text-label-base-*
```

### Where to Find the Mappings

| Token type | File | Mapping section |
|---|---|---|
| Colors | `assets/css/tokens/colors.css` | Section 2: "Compat Aliases" — flat names → `--color-*` |
| Typography | `assets/css/tokens/typography.css` | "Deprecated" section — Figma composite names → `--text-*` |

### Quick Lookup Steps

1. Note the token name from Figma (e.g., `accent-bg-hover`).
2. Open the relevant CSS file and search the compat/deprecated section.
3. Read the comment to find the semantic token (e.g., `→ --color-accent-bg-hover`).
4. Use that semantic token in your CSS: `var(--color-accent-bg-hover)`.

### Key Naming Differences

*   **Color prefix:** All color tokens gain a `--color-` prefix (e.g., `bg-primary` → `--color-bg-primary`).
*   **Word reorder:** Negative/Warning/Positive background tokens flip the category and role (e.g., Figma `bg-negative` → CSS `--color-negative-bg`).
*   **Dash before numbers:** Support tokens add a dash (e.g., `support-bg1` → `--color-support-bg-1`).
*   **Typography prefix:** All typography tokens gain a `--text-` prefix (e.g., `heading-1` → `--text-heading-1`).
*   **"medium" → "base":** Figma's `paragraph/medium` and `label/medium` are called `paragraph-base` and `label-base` in CSS.

---

## 1. Typography

**Font Family:** `Proxima Nova`, sans-serif.

### Headings
Headings are used to establish hierarchy and structure in the content.
*   **Heading 1 (`heading-1`)**: Main page titles. Use once per page.
*   **Heading 2 (`heading-2`)**: Major section headers.
*   **Heading 3 (`heading-3`)**: Sub-section headers or card titles.
*   **Heading 4 (`heading-4`)**: Minor section headers.
*   **Heading 5 (`heading-5`)**: Small grouping titles or widget headers.
*   **Heading 6 (`heading-6`)**: The smallest heading, used for low-level structure or distinct UI elements.

### Paragraphs
Used for body text and long-form content.
*   **Paragraph Large**: introductory text or lead paragraphs that need emphasis.
*   **Paragraph Base**: The default size for standard body text, articles, and descriptions.
*   **Paragraph Small**: Helper text, captions, or legal disclaimers.
*   **Bold Variants**: Use for emphasis within the respective paragraph size (e.g., highlighting key terms).

### Labels
Labels are compact text styles used for UI components, not long-form reading.
*   **Label XL**: Large UI elements or emphasized data points.
*   **Label Large**: Standard buttons, tabs, and navigation items.
*   **Label Base**: Form labels, table headers, and badges.
*   **Label Small**: Metadata, timestamps, or small tags.
*   **Bold Variants**: Use for selected states or high-priority UI labels.

---

## 2. Colors

### Neutral Colors
These form the backbone of the interface structure.

#### Backgrounds
*   **`bg-primary`**: The main surface color (White). Used for content cards and main layouts.
*   **`bg-secondary` / `bg-muted`**: Subtle, light gray backgrounds. Used for sidebars, page backgrounds, or grouped sections.
*   **`bg-tertiary`**: Darker gray background. Used for distinct areas or pressed states.
*   **`bg-overlay`**: Semi-transparent black. Used behind modals or drawers to dim the rest of the interface.

#### Text
*   **`text-primary`**: High contrast (Near Black). Use for headings and main body content.
*   **`text-secondary`**: Medium contrast (Dark Gray). Use for supporting text, metadata, and labels.
*   **`text-tertiary`**: Low contrast (Gray). Use for placeholders or subtle hints.
*   **`text-disabled`**: Very low contrast. Use for unselected or disabled text elements.
*   **`text-on-color`**: White text. Use on top of dark or semantic background colors for readability.

#### Borders
*   **`border-primary`**: Default border color for inputs, cards, and dividers.
*   **`border-light`**: Subtle dividers or borders on colored backgrounds.

### Semantic Colors
Use these colors to communicate state or intent.

#### Accent (Blue)
Represents the primary brand color and interactive elements.
*   **Usage**: Primary buttons, active links, selected states, and focus indicators.
*   **Variants**: `hover` and `active` states provide interaction feedback. `light` is used for low-priority accent backgrounds (e.g., selected row background).

#### Negative (Red)
Represents danger, errors, or destructive actions.
*   **Usage**: Delete buttons, error messages, and validation alerts.
*   **`bg-negative-light`**: Soft background for error banners.

#### Warning (Yellow)
Represents caution or non-critical alerts.
*   **Usage**: Warning banners, "needing attention" states, or pending actions.

#### Positive (Green)
Represents success, completion, or safety.
*   **Usage**: Success toasts, "completed" badges, and confirm actions.

### Data & Categorization
#### Analytics & Support Colors
A palette of distinct colors (`analytics-1` through `10`, `support-fg/bg`) designed for:
*   **Data Visualization**: Charts, graphs, and progress bars.
*   **Categorization**: Tags, labels, or avatars where differentiation is needed without strict semantic meaning (like error/success).
