# Button Component Guidelines

This document captures the architecture, decisions, and rules for the button component system. Reference this before building or modifying any button.

---

## 1. Architecture

### Multi-file CSS — one file per concern

```
button-base.css         → Shared structure: display, alignment, sizes, padding, font, SVG, transitions
button-standard.css     → Accent (blue) color theme: Primary / Secondary / Tertiary × 4 states
button-destructive.css  → Negative (red) color theme: same 3 variants × 4 states
button-link.css         → Fixed-height link style, own padding/border rules
button-icon.css         → Square aspect ratio, icon-only, 4 style variants
button-dropdown.css     → Compositional overlay — asymmetric padding for chevron
button-split.css        → Compositional overlay — btn-group container with separator
```

**Why separate files, not one monolith:**
- Each file maps 1:1 to a Figma component set — easier to audit against designs.
- Link and Icon are structurally distinct (different sizing models) — merging them would require many overrides.
- Dropdown and Split compose *on top of* standard colors — they're layout add-ons, not replacements.
- Each type's variant matrix is large — a single file would be unmanageable.

### Class composition

Buttons are built by stacking classes:

```html
<!-- Structure + Size + Style -->
<button class="btn btn-md btn-primary">Label</button>

<!-- Structure + Size + Style + Icon position -->
<button class="btn btn-md btn-secondary icon-left">
    <span class="icon-placeholder"><svg>…</svg></span>
    Label
</button>

<!-- Structure + Size + Compositional overlay + Style -->
<button class="btn btn-md btn-dropdown btn-primary">Label <svg>…</svg></button>
```

The base `.btn` class provides structure. Size classes (`.btn-md`, `.btn-sm`, `.btn-xs`) set padding/font. Style classes (`.btn-primary`, `.btn-secondary`, etc.) set colors. Icon classes (`.icon-left`, `.icon-right`) adjust padding for optical balance.

### Variant matrix formula

When building a showcase page, use this formula to verify full coverage:

```
Total variants = Styles × Sizes × Layouts × States
```

Example — Standard Button:
- Styles: 3 (Primary, Secondary, Tertiary)
- Sizes: 2 (Medium, Small)
- Layouts: 3 (Label only, Left Icon, Right Icon)
- States: 4 (Default, Hover, Active, Disabled)
- Total: 3 × 2 × 3 × 4 = **72 variants**

Note: Not every combination exists in Figma. For instance, Tertiary buttons have no disabled state in the Figma spec — but CSS handles the disabled state gracefully anyway (transparent bg + muted text). When Figma omits a state, the CSS still needs to handle it because users can add the `disabled` attribute to any button.

---

## 2. The Border Model — Figma vs CSS

### The problem

Figma uses **"inside" borders** — the 1px border sits *inside* the element boundary, so a 32px button in Figma is 32px total including the border.

CSS has **no native "inside border"**. The `border` property always participates in the box model. With `box-sizing: border-box`, a 1px border on each side eats 2px from the available content/padding area.

### Our decision

**Use real Figma padding values. Accept the 2px difference.**

We do NOT subtract border from padding. The padding in CSS matches Figma exactly. The rendered height is 2px taller than Figma because CSS border adds to total height.

| Size | Figma padding | Figma height | CSS rendered height | Why |
|------|--------------|-------------|--------------------|----|
| Medium | 8px top/bottom | 32px | 34px | +2px from 1px border × 2 |
| Small | 4px top/bottom | 24px | 26px | +2px from 1px border × 2 |
| XSmall | 2px top/bottom | 16px | 18px | +2px from 1px border × 2 |

### Alternative considered and rejected: `outline` as inside border

CSS `outline` with `outline-offset: -1px` draws inside the element without affecting the box model — technically the closest CSS equivalent to Figma's "inside" border. We rejected it because:
- It requires converting all `border-color` state changes to `outline-color` across every button file (~11 property renames).
- Split button separators use directional `border-right` which `outline` can't replicate (outlines aren't directional).
- `outline` is conventionally associated with focus indicators, creating conceptual confusion.
- The 2px height difference is a reasonable trade-off for simpler, more maintainable CSS.

### `box-sizing: border-box` matters

The base `.btn` sets `box-sizing: border-box`. This means border and padding are included in any explicit width/height. This is why icon buttons (which set explicit `width`/`height`) work correctly with `border: none; padding: 0` — the full dimension goes to the content area.

### What NOT to do

- **Never subtract border from padding** to hit the Figma height. Values like `7px` or `3px` are hacks that don't match any design token and break when border width changes.
- **Never use `box-shadow: inset 0 0 0 1px`** as a border replacement. It's a visual hack, not a standard border.
- **Never hardcode `height`** on standard text buttons. Height must be driven by padding + line-height.

---

## 3. Sizing & Padding

### Standard text buttons — padding drives height

```
Rendered height = border-top + padding-top + line-height + padding-bottom + border-bottom
```

| Size class | Vertical padding | Horizontal padding | Font | Line-height | Min-width |
|-----------|-----------------|-------------------|------|-------------|-----------|
| `.btn-md` | `var(--space-xs)` = 8px | `var(--space-md)` = 16px | 14px | 16px | 48px |
| `.btn-sm` | `var(--space-2xs)` = 4px | `var(--space-xs)` = 8px | 14px | 16px | 48px |
| `.btn-xs` | 2px (no token) | `var(--space-2xs)` = 4px | 10px | 12px | none |

### Icon buttons — explicit dimensions, NOT padding-driven

Icon buttons set `padding: 0` and `border: none`, then use explicit `width` and `height`:

| Size class | Dimensions |
|-----------|-----------|
| `.btn-icon.btn-md` | 32 × 32px |
| `.btn-icon.btn-sm` | 24 × 24px |
| `.btn-icon.btn-xs` | 16 × 16px |

Since icon buttons have `border: none`, the border model discussion doesn't apply to them.

### Link buttons — fixed height, own rules

Link buttons set `border: none` and use a fixed `height: var(--height-24)` (24px) with tiny padding (2px 4px). They don't follow the standard padding model.

### Asymmetric padding for icons

When a text button has an icon, the icon side gets less horizontal padding for optical balance:

**Medium:**
- `.icon-left`: left 12px (−4px), right 16px
- `.icon-right`: left 16px, right 12px (−4px)
- `.icon-both`: 12px on both sides

**Small:**
- `.icon-left`: left 8px, right 12px (+4px)
- `.icon-right`: left 12px (+4px), right 8px

---

## 4. Icons — Inline SVG, Not `<img>`

### Why inline `<svg>` with `fill="currentColor"`

Button icons **must change color** across states — white on a blue primary, dark on secondary default, blue on secondary hover, gray on disabled. The icon color must follow the button's `color` property automatically.

- **Inline `<svg>`** with `fill="currentColor"` inherits the parent's CSS `color`. State changes flow automatically — zero extra CSS per icon.
- **`<img src="icon.svg">`** loads the SVG as an external resource. CSS `color` has no effect. The icon is stuck with whatever `fill` is hardcoded in the file.

Use `<img>` **only** when the icon is always one fixed colour and never changes across states.

### Every icon must be wrapped in `.icon-placeholder`

```html
<!-- Correct -->
<span class="icon-placeholder">
    <svg viewBox="0 0 24 24" fill="none">
        <path d="…" fill="currentColor"/>
    </svg>
</span>

<!-- Wrong — bare SVG, no wrapper -->
<svg viewBox="0 0 24 24"><path d="…"/></svg>
```

### Icon sizing in buttons

**Text buttons** (standard, destructive, dropdown, split): The base rule `.btn svg` sets all icons to 16px × 16px (`--size-icon-md`) with `fill: currentColor` and `flex-shrink: 0`. This applies to both `.btn-md` and `.btn-sm` text buttons — the icon size does not change between text button sizes.

**Icon-only buttons** (`.btn-icon`): The icon display size varies by button size. The button is a square container and the icon is larger relative to the container than in text buttons:

| Button size class | Button dimensions | Icon SVG display size | CSS rule |
|-------------------|------------------|-----------------------|----------|
| `.btn-icon.btn-md` | 32 × 32px | **24 × 24px** (`--size-icon-xl`) | Overrides base 16px |
| `.btn-icon.btn-sm` | 24 × 24px | **16 × 16px** (`--size-icon-md`) | Inherits from `.btn svg` |
| `.btn-icon.btn-xs` | 16 × 16px | **16 × 16px** (`--size-icon-md`) | Inherits from `.btn svg` |

Key points:
- Small and XSmall icon buttons share the same 16px icon — only the container shrinks.
- Medium icon buttons need an explicit CSS override because the base `.btn svg` rule only provides 16px.
- The SVG `viewBox` is independent of the display size — it defines the coordinate space of the path data (typically `0 0 24 24` for icons from the library, or `0 0 16 16` for small custom icons). CSS `width`/`height` controls the rendered size. Don't change the `viewBox` to match the display size.

### Using icons from the library

Icon SVGs live in `assets/images/icons/`. When using one in a button:
1. Open the SVG file and copy the `<path>` element(s).
2. Wrap in `<svg viewBox="0 0 24 24" fill="none">` (keep the original viewBox).
3. Change any hardcoded `fill="#444F5C"` (or similar) to `fill="currentColor"`.
4. Wrap the whole thing in `<span class="icon-placeholder">`.

```html
<!-- Source file has: fill="#444F5C" — change to currentColor -->
<span class="icon-placeholder">
    <svg viewBox="0 0 24 24" fill="none">
        <path fill-rule="evenodd" clip-rule="evenodd" d="M12 18C15.3137…" fill="currentColor"/>
    </svg>
</span>
```

---

## 5. Token Usage

### Every value must come from a token

| Property type | Token family | Example |
|---|---|---|
| Colors | `--color-*` | `--color-accent-bg`, `--color-text-primary` |
| Font size, weight, line-height | `--text-*`, `--font-weight-*` | `--text-label-base-size` |
| Spacing / padding / gap | `--space-*`, `--gap-*` | `--space-md` (16px) |
| Heights | `--height-*` | `--height-32` |
| Border radius | `--radius-*` | `--radius-2xs` (2px) |
| Border width | `--border-width-*` | `--border-width-2xs` (1px) |
| Icon dimensions | `--size-icon-*` | `--size-icon-md` (16px) |
| Transitions | `--transition-*`, `--ease-*` | `--transition-base` (200ms) |

### When no token exists — hardcode with a comment

```css
padding: 2px var(--space-2xs);   /* 2px — no 2px spacing token */
font-size: 10px;                 /* no label-xs typography token */
```

Never leave a magic number without a comment explaining why it's hardcoded.

### Figma token names ≠ CSS token names

Figma uses older flat names. CSS uses semantic `--color-*` prefixed names. Always translate:

| Figma says | CSS uses |
|-----------|---------|
| `accent-bg` | `--color-accent-bg` |
| `bg-negative` | `--color-negative-bg` |
| `border-dark` | `--color-border-dark` |
| `label/medium` | `--text-label-base-*` |

**Lookup workflow:** Read the Figma token → search the compat/deprecated section in `colors.css` or `typography.css` → use the semantic token it maps to.

### Token chain resolution — verifying against Figma

Tokens use `var()` chains. To verify a CSS token matches a Figma hex value, you must trace the full chain:

```
CSS property:           var(--color-accent-bg-light)
  → colors.css:         --color-accent-bg-light: var(--primitive-color-blue-50)
    → primitives.css:   --primitive-color-blue-50: #ebf4ff
```

When Figma says a color is `#ebf4ff`, and your CSS uses `--color-accent-bg-light`, trace the chain to confirm they resolve to the same hex value.

### Gotcha: similar-sounding tokens with different values

Token names can be misleading. Example from this project:
- `--color-bg-hover` resolves to `#f4f5f6` (neutral gray) — for generic surface hovers
- `--color-accent-bg-light` resolves to `#ebf4ff` (blue tint) — for interactive element hovers

For button secondary/tertiary hover backgrounds, Figma uses the blue tint (`#ebf4ff`), NOT the neutral gray. The correct token is `--color-accent-bg-light`. Choosing `--color-bg-hover` because the name sounds right will produce a visually wrong result. **Always verify the resolved hex value against Figma, not just the token name.**

---

## 6. State Handling

### Dual selectors for testability

Every state supports both CSS pseudo-classes and utility classes:

```css
.btn-primary:hover,
.btn-primary.hover { … }

.btn-primary:disabled,
.btn-primary.disabled { … }
```

The `.hover`, `.active`, `.disabled` classes exist so showcase pages can display all states simultaneously without requiring mouse interaction.

### Disabled patterns

**Filled buttons** (primary, destructive-primary, action-filled, destructive-filled):
- Gray background: `--color-bg-disabled`
- Muted text: `--color-text-on-color-disabled`
- Transparent border

**Ghost/outline buttons** (secondary, tertiary, destructive-secondary, destructive-tertiary, action-ghost, destructive-ghost):
- Transparent background
- Muted text: `--color-text-on-color-disabled`
- Disabled border: `--color-border-disabled` (for secondary) or transparent (for tertiary/ghost)

---

## 7. Do's and Don'ts

### Do

- **Use padding to drive height.** Set vertical padding and let the box model determine total height.
- **Use spacing tokens for padding.** `var(--space-xs)` not `8px`.
- **Use `fill="currentColor"` on all button SVG icons.** The icon inherits the button's text color.
- **Wrap every icon in `.icon-placeholder`.** No bare `<svg>` or `<img>` inside buttons.
- **Add `.icon-left` or `.icon-right` class** when a text button has an icon. This triggers asymmetric padding.
- **Support both `:state` and `.state`** in every new button variant for showcase flexibility.
- **Comment hardcoded values** that lack a token equivalent.
- **Use `border-color` for state borders.** The base `.btn` sets `border: 1px solid transparent` — type files just change the color.

### Don't

- **Don't hardcode `height` on text buttons.** Height is padding-driven. Exception: icon buttons and link buttons.
- **Don't subtract border width from padding** to hit exact Figma heights. Use the real Figma padding values.
- **Don't use `<img>` tags for button icons.** They can't inherit CSS `color` for state changes. The only exception is truly fixed-colour icons.
- **Don't use CSS `filter` to recolor icons.** Banned by design system rules. Color must come from `currentColor` inheritance.
- **Don't use `box-shadow` as a fake border.** Use real `border` for structural borders.
- **Don't put `<style>` blocks in HTML showcase pages.** All CSS must be in external files.
- **Don't use legacy Figma token names in CSS.** Always translate to `--color-*` semantic names.
- **Don't duplicate base rules in type files.** Things like `fill: currentColor`, `cursor: not-allowed`, `font-family` belong in `button-base.css` only.
- **Don't set `min-width` on icon buttons, dropdown buttons, or split triggers.** They use `min-width: auto` to override the base 48px constraint.

---

## 8. File Reference

| File | Purpose | Depends on |
|------|---------|-----------|
| `button-base.css` | Shared structure, sizes, padding, SVG rules | Tokens only |
| `button-standard.css` | Primary / Secondary / Tertiary (accent blue) | `button-base.css` |
| `button-destructive.css` | Destructive Primary / Secondary / Tertiary (negative red) | `button-base.css` |
| `button-link.css` | Link-style buttons (fixed 24px height) | `button-base.css` |
| `button-icon.css` | Icon-only square buttons (4 styles) | `button-base.css` |
| `button-dropdown.css` | Dropdown layout overlay (chevron + asymmetric padding) | `button-base.css` + a style file |
| `button-split.css` | Split button group (separator, border overlap, trigger) | `button-base.css` + a style file |
| `icon-placeholder.css` | Icon wrapper component (3 variants: Basic, Filled, Numeric) | Tokens only |

### HTML `<head>` link order for showcase pages

```html
<link rel="stylesheet" href="../assets/css/tokens/primitives.css">
<link rel="stylesheet" href="../assets/css/tokens/colors.css">
<link rel="stylesheet" href="../assets/css/tokens/typography.css">
<link rel="stylesheet" href="../assets/css/scaffolding/showcase.css">
<link rel="stylesheet" href="../assets/css/components/icon-placeholder.css">
<link rel="stylesheet" href="../assets/css/components/button-base.css">
<link rel="stylesheet" href="../assets/css/components/button-standard.css">
<!-- Add other button type CSS as needed -->
```

Order matters: tokens first, then scaffolding, then icon-placeholder, then button-base, then button type files.

---

## 9. Gotchas & Lessons Learned

These are specific issues encountered during implementation that are easy to repeat.

1. **Hover background token mismatch.** `--color-bg-hover` (neutral gray #f4f5f6) and `--color-accent-bg-light` (blue tint #ebf4ff) sound similar but look completely different. Button secondary/tertiary hovers use the accent (blue) one. Always trace the token chain to the final hex value.

2. **Split trigger needs `min-width: auto`.** The base `.btn-md` sets `min-width: 48px`. Without `min-width: auto` on `.btn-split-trigger`, the small chevron-only trigger renders at 48px wide instead of its natural ~34px.

3. **Icon buttons need explicit height when base uses padding-driven sizing.** Since `.btn-icon` sets `padding: 0`, the padding-driven height from base produces 0-height buttons. Icon buttons must explicitly set `width` and `height`.

4. **Secondary split buttons overlap borders.** Two adjacent `.btn-secondary` buttons each have a 1px border. Without `margin-left: -1px` on the second button, you get a doubled 2px border at the seam. The hovered/active button uses `z-index: 2` to appear on top.

5. **Split primary separator is a real `border-right`.** The separator between the primary action and trigger uses `border-right: 1px solid rgba(255, 255, 255, 0.2)`. This has no token — the white-at-20%-opacity is hardcoded with a comment.

6. **Browser cache after CSS changes.** After modifying CSS files, the preview server may serve stale cached versions. Always force-reload (Ctrl+Shift+R) when verifying CSS changes.

7. **Dropdown and split buttons are compositional.** They don't define their own colors — they rely on a standard/destructive style class being present. `.btn.btn-md.btn-dropdown.btn-primary` needs both `button-dropdown.css` AND `button-standard.css` loaded.

8. **Tertiary has no disabled state in Figma.** The Figma spec doesn't include a disabled Tertiary variant, but the CSS handles it anyway (transparent bg + muted text). This is intentional — developers can still disable any button.
