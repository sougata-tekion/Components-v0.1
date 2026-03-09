# Component Implementation Instructions & Learned Best Practices

These instructions summarize the workflow and best practices established during the implementation of the Button component. Follow these steps for future component implementations to ensure accuracy and visual fidelity.

## 1. Preparation & Analysis

*   **Token Review:** Before writing code, inspect `assets/css/tokens/primitives.css`, `assets/css/tokens/colors.css`, and `assets/css/tokens/typography.css` to understand the available variables. Tokens follow a 3-layer architecture: Primitives → Semantics → Components.
*   **Variant Scoping:** Check explicitly which variants exist for *this specific component*. Do not assume parity with other components (e.g., just because "Standard Button" has a Tertiary style doesn't mean "Split Button" does).
*   **Variant Matrix:** Explicitly calculate the total number of variants required.
    *   *Formula:* `(Styles) x (Sizes) x (Layouts/Icons) x (States)`
    *   *Example:* 3 Styles (Pri/Sec/Ter) * 2 Sizes (Md/Sm) * 3 Layouts (Label/Left/Right) * 4 States (Def/Hov/Act/Dis) = **72 Variants**.
    *   **Rule:** Implementation must support *all* permutations unless explicitly restricted.

## 2. Figma Inspection (The "Due Diligence" Phase)

Do not rely on a cursory glance. You must drill down into specific Figma nodes for *each* variant type, as properties often differ subtly.

*   **⚠️ Figma → CSS Token Translation (CRITICAL):**

    The Figma design file uses an **older naming convention** for tokens. The CSS codebase has since migrated to a **newer semantic naming convention**. When reading token names from Figma, you **must** translate them to their modern CSS equivalents before writing any code.

    **Never use Figma's token names directly in component CSS.** Always look up the mapping first.

    *   **Where to find the mappings:**
        *   **Colors:** `assets/css/tokens/colors.css` — Section 2 ("Compat Aliases") maps flat Figma names to `--color-*` semantic tokens. Each alias has a comment showing the replacement.
        *   **Typography:** `assets/css/tokens/typography.css` — The "Deprecated" section maps old Figma composite style names to `--text-*` semantic tokens.

    *   **Translation workflow:**
        1.  Read the token name from Figma (e.g., `bg-primary`, `border-dark`, `heading/1`, `paragraph/medium`).
        2.  Search the compat/deprecated section in the relevant CSS file for that name.
        3.  Use the **semantic token** it points to in your CSS (e.g., `--color-bg-primary`, `--color-border-dark`, `--text-heading-1`, `--text-paragraph-base`).

    *   **Common naming differences to watch for:**

        | Figma name | CSS semantic token | Note |
        |---|---|---|
        | `bg-primary` | `--color-bg-primary` | Added `color-` prefix |
        | `border-dark` | `--color-border-dark` | Added `color-` prefix |
        | `bg-negative` | `--color-negative-bg` | Prefix moved + `color-` added |
        | `support-bg1` | `--color-support-bg-1` | Dash before number + `color-` prefix |
        | `heading/1` | `--text-heading-1` | Slash → dash, `text-` prefix |
        | `paragraph/medium` | `--text-paragraph-base` | "medium" renamed to "base" |
        | `label/medium` | `--text-label-base` | "medium" renamed to "base" |

    *   **Rule:** If a Figma token name does not appear in the compat/deprecated mapping, it may be a new token. Check the semantic section (Section 1 of `colors.css` or the main `:root` block in `typography.css`) before inventing a new variable.

*   **Colors & Tokens:**
    *   **Don't Guess:** Never assume a border is just `border-primary`. In the Button task, the Secondary button border was actually `border-dark` (#969aa3), and Tertiary text was `text-secondary` (#444f5c).
    *   **Disabled States:** Check disabled states specifically. They often use specific "on-color-disabled" tokens rather than generic disabled text colors.
    *   **Backgrounds:** Check if backgrounds are transparent or explicitly white (`bg-primary`).
*   **Geometry:**
    *   **Border Radius:** Check exact corner radius values (e.g., 2px vs 8px).
    *   **Dimensions:** Inspect specific `height` and `padding` values for every size variant.
        *   *Example:* Medium = 32px height, 16px padding. Small = 24px height, 8px padding.

## 3. Implementation Guidelines (CSS)

*   **Semantic Tokens Only:** Always use the modern `--color-*` and `--text-*` semantic token names in component CSS. Never use the flat/legacy names from Figma (e.g., write `var(--color-border-dark)` not `var(--border-dark)`). The compat aliases exist solely for backward compatibility with older code — new code must not rely on them.
*   **No Hex Codes:** Tokens resolve to hex values, so use `var()` directly — never hardcode hex values or wrap in `rgb()`.
*   **Primitives for Structure:** All non-color, non-typography values must use semantic aliases from `primitives.css` wherever a match exists. Only keep a value hardcoded if no matching primitive is available (add a comment explaining why).

    | Property type | Token family | Examples |
    |---|---|---|
    | Spacing / padding / gap | `--space-*` / `--gap-*` | `--space-xs` = 8px, `--gap-2xs` = 4px |
    | Element heights | `--height-*` | `--height-16`, `--height-24` |
    | Border radius | `--radius-*` | `--radius-full` for pills, `--radius-2xs` = 2px |
    | Border width | `--border-width-*` | `--border-width-2xs` = 1px |
    | Icon / SVG sizes | `--size-icon-*` | `--size-icon-xs` = 12px, `--size-icon-md` = 16px |
    | Transitions | `--transition-*` | `--transition-base` = 200ms, `--transition-fast` = 150ms |
    | Letter spacing | `--letter-spacing-*` | `--letter-spacing-normal` = 0 |

    > **Rule:** Never reference `--primitive-*` tokens directly in component CSS. Always go through the Layer 2 semantic aliases (`--radius-*`, `--space-*`, etc.).

*   **Icon Placeholder for All Icons (MANDATORY):** Whenever a component contains an icon, **always** wrap it in the icon-placeholder component (`<span class="icon-placeholder">…</span>`). Never use bare `<svg>` or `<img>` elements directly inside components.

    *   **Choose the correct variant** from the Figma design. The variant is marked on the component node itself:
        *   **01 · Basic** — no background, container wraps icon tightly. Sizes: xs (16), sm (24), md (32), lg (40).
        *   **02 · Filled** — colored background + padding. Sizes: sm–xxl. Shapes: circle, rect.
        *   **03 · Numeric** — numbered badge. Sizes: sm–lg. Shapes: circle, rect.
    *   **Inline `<svg>` with `fill="currentColor"`:** Use inline SVGs (path data from `assets/images/icons/`) inside the `.icon-placeholder` wrapper. Set `fill="currentColor"` on the path so the icon inherits the parent component's `color` property — which is already controlled via color tokens (e.g., `var(--color-text-on-color)` for white-on-dark, `var(--color-text-secondary)` for neutral). **Never use hardcoded fill colors or CSS `filter` hacks.**
    *   **`<img>` fallback:** Use `<img src="…">` only when colour adaptation is not needed (i.e., the icon is always one fixed colour). For icons that must change colour per variant, always prefer inline `<svg>` with `fill="currentColor"`.
    *   **If no size class matches** the Figma icon dimensions, use the bare `.icon-placeholder` class (no size modifier) and control icon dimensions from the parent component's CSS.
    *   **Link `icon-placeholder.css`** in any showcase page that uses icons — add it before the component CSS in the `<link>` order.

*   **Pseudo-classes:** Implement `:hover`, `:active`, and `:disabled` mapped strictly to the Figma prototype's state colors.
*   **Box Model:** Use `inline-flex` for alignment consistency.

## 4. Showcase & Verification

*   **Grouping Strategy:** Grouping by **Style** (e.g., "Primary", "Secondary") is generally more effective for verifying visual consistency across states than grouping by Size.
*   **Grid Layout:** Use robust CSS Grids for showcase pages to prevent alignment issues.
    *   Ensure columns are consistent (e.g., Label row vs Button row).
    *   Prevent elements (like Icons) from leaking outside their containers.
*   **Completeness Check:** Verify that every single calculated variant from step 1 is present on the page.
*   **Index Registration:** After creating the showcase HTML, add a nav entry in `index.html`. Place it under the correct group (`Buttons`, `Form Controls`, `Data Display`, etc.) in alphabetical order using the pattern:
    ```html
    <button class="nav-item nav-item--indented" data-src="components/<name>.html">Label</button>
    ```
    If no existing group fits, create a new `<div class="nav-group-label">` section.

## Use Case: Button Component Context

**What went wrong initially:**
1.  **Missing Variants:** Only implemented 36 out of 72 variants initially.
2.  **Incorrect Tokens:** Assumed generic `border-primary` for Secondary buttons (was actually `border-dark`).
3.  **Layout alignment:** Tertiary icons broke the presentation grid.
4.  **Border Radius:** Defaulted to 8px instead of the design's 2px.

**Correction Steps:**
1.  Re-checked Figma to find specific color tokens for non-standard states.
2.  Refactored HTML to group by Style for better readability.
3.  Expanded grid to cover all 72 permutations.
4.  Hardcoded specific height/padding from Figma properties.

## Use Case: Split Button Logic (The "Parity Trap")

**What went wrong:**
*   **Assumption of Parity:** Implemented Tertiary and Destructive variants because the "Standard Button" had them.
*   **Reality:** The design for "Split Button" *only* included Primary and Secondary variants.

**Correction Steps:**
1.  **Strict Scope adherence:** Removed the extra variants to match the Figma file exactly.

2.  **Lesson:** If it's not in the Figma node, it doesn't exist. Do not "complete the set" based on other components.

## Use Case: Icon Button Sizing & States

**What was unique:**
*   **Square Aspect Ratio:** Unlike other buttons, Icon Buttons must have equal width and height.
*   **New Size Introduced:** Found an "XSmall" (16x16) size variant that didn't exist for other buttons.
*   **State Nuances:**
    *   **Ghost vs Filled Disabled:** "Filled" variants keep their background color when disabled, but "Ghost" variants must become transparent. A single common `.disabled` rule wasn't enough.
    *   **Unified Hover/Active Tints:** Action and Destructive styles often reuse specific hover/active background tints that need to be carefully mapped.

**Learnings:**
1.  **Check for "Hidden" Sizes:** Always verify if a component has unique size variants (like XS) not present in the main design system.
2.  **State-Specific Transparency:** Explicitly check if "Disabled" means "Gray Background" or "Transparent Background" for each variant type.
3.  **Icon display size ≠ button size ≠ viewBox:** For icon-only buttons, the icon SVG display size is determined by the Figma "Icon Size" wrapper inside the button, not by the button's outer dimensions. Always check the Figma node for the actual icon display size within the component. The sizing rule for icon buttons is:

    | Button size | Button dimensions | Icon display size |
    |---|---|---|
    | Medium | 32 × 32px | **24 × 24px** |
    | Small | 24 × 24px | **16 × 16px** |
    | XSmall | 16 × 16px | **16 × 16px** |

    Small and XSmall share the same icon size — only the container shrinks. The CSS `viewBox` attribute is unrelated to display size; it defines the SVG path's coordinate space and should match the source icon (e.g., `0 0 24 24` for library icons). CSS `width`/`height` on the SVG element controls the rendered size.

## Use Case: File Structure Refactor (The "Single Source of Truth" Principle)

**What was wrong:**
*   **Split CSS locations:** Button CSS lived in `assets/css/`, while newer component CSS (checkbox, radio, badge, lozenge, button-group) was co-located alongside HTML in `components/`. No consistent rule for where CSS goes.
*   **Duplicated scaffolding:** Every HTML showcase page had a `<style>` block with ~30-50 lines of nearly identical layout CSS (body padding, container, grid headers, row labels, etc.). Changes had to be repeated across 12 files.
*   **Hardcoded hex values in scaffolding:** Some pages used `#f5f5f5`, `#f8fafc`, `#eee`, `#888`, `#666` instead of design tokens for backgrounds, borders, and text. These would drift from the token system over time.

**What was done:**
1.  Centralised all CSS under `assets/css/` with three clear subdirectories:
    *   `tokens/` — Color and typography design tokens.
    *   `components/` — One CSS file per component, referencing tokens only.
    *   `scaffolding/` — A single `showcase.css` for all showcase page layout styles.
2.  Extracted all inline `<style>` blocks from 12 HTML files into `showcase.css`, with modifier classes for per-page variations (e.g., `.showcase-container--narrow`, `.variant-grid--wide-label`, `.grid-container--5col`).
3.  Replaced all hardcoded hex values with token references.
4.  Added `assets/fonts/` and `assets/js/` directories for future use.
5.  HTML files in `components/` are now purely HTML — no co-located CSS, no inline styles.

**Learnings:**
1.  **One source of truth for layout:** When 80%+ of your scaffolding CSS is identical across pages, extract it into a shared file. Use BEM-style modifiers (e.g., `--narrow`, `--wide-label`) for the 20% that varies.
2.  **Never hardcode hex in scaffolding:** Even "throwaway" layout styles should use tokens. When token values change, scaffolding should update automatically.
3.  **Co-location vs centralisation:** Co-locating CSS next to HTML feels convenient early on, but breaks down as the system grows. A clear `assets/css/components/` directory scales better and makes the dependency graph explicit via `<link>` tags.
4.  **Class name conflicts across pages:** When consolidating inline styles, watch for the same class name (e.g., `.section-title`, `.grid`) being styled differently on different pages. Resolve with modifiers or renamed classes rather than letting specificity fights emerge.

## Use Case: 3-Layer Token Architecture Migration

**What was wrong:**
*   **Flat token structure:** All tokens lived in two files (`colors.css` + `typography.css`) with no layering. Raw values and semantic names were mixed together.
*   **Space-separated RGB format:** Colors were stored as `--bg-primary: 255 255 255` and consumed via `rgb(var(--bg-primary))`. This made every color reference verbose and prevented using hex values directly.
*   **Naming drift:** The Figma file used names like `--bg-negative`, `--support-bg1`, `--support-fg1`, while the app codebase used `--negative-bg`, `--support-bg-1`, `--support-fg-1`. No mapping existed between the two.

**What was done:**
1.  Adopted a **3-layer token architecture** from the app's `app-tokens.css`:
    *   **Layer 1 — Primitives** (`primitives.css`): Raw hex values, spacing scale, heights, border-radius, shadows, transitions, z-index, etc. Also includes non-color/non-typography semantic aliases (spacing, height, radius, border-width, shadow, transition, icon-size, z-index).
    *   **Layer 2 — Semantics** (`colors.css` + `typography.css`): Contextual meaning applied to primitives. Colors reference primitives via `var()` chains. Typography keeps font faces and the typographic scale.
    *   **Layer 3 — Components** (`components.css`): Per-component token assignments. Currently fully commented out — will be activated as components mature.
2.  Switched color format from **space-separated RGB to hex**. All component CSS migrated from `rgb(var(--token))` to `var(--token)` (205 occurrences across 11 files).
3.  Created a **deprecated alias layer** in `colors.css` with 29 old Figma names mapped to new names:
    *   `--bg-negative` → `--negative-bg` (4 tokens)
    *   `--support-bg1` through `--support-bg12` → `--support-bg-1` through `--support-bg-12`
    *   `--support-fg1` through `--support-fg12` → `--support-fg-1` through `--support-fg-12`
    *   `--font-sans` → `--font-family` (in typography.css)
4.  Updated HTML `<link>` order: `primitives.css` → `colors.css` → `typography.css` → `showcase.css` → component CSS.

**Learnings:**
1.  **Hex is cleaner than RGB wrappers:** Using hex tokens consumed directly via `var()` eliminates the `rgb(var())` boilerplate and makes CSS more readable. The tradeoff is losing the ability to do `rgba(var(--color), 0.5)` — use separate opacity tokens or hardcode specific alpha variants when needed.
2.  **Deprecated aliases enable incremental migration:** Rather than renaming everything at once (breaking Figma MCP reads), keep old names as `var()` aliases pointing to the new names. Each deprecated alias has a comment showing the replacement. After remapping from Figma, the deprecated section can be removed.
3.  **Pre-check mapping completeness before migration:** Before creating deprecated aliases, verify every old name has a corresponding new name. A single unmapped token would silently break.
4.  **Comment out, don't delete:** Component-level tokens from the app were preserved as a commented-out block in `components.css`. This serves as a reference for future component token activation without needing to re-extract from the app codebase.

## Use Case: Primitive Token Audit (Badge & Lozenge)

**What was missed initially:**
*   Token migration passes focused only on color token names (`--bg-negative` → `--color-negative-bg`) and typography tokens.
*   Structural/geometry values like `height: 16px`, `padding: 0 4px`, `border-radius: 99px`, `border: 1px solid`, and `gap: 4px` were left as hardcoded pixel values, even though matching semantic aliases existed in `primitives.css`.

**What was done:**
*   Audited every hardcoded value in the component CSS against the primitive token tables.
*   Replaced all values that had a matching semantic alias (e.g., `16px` → `var(--height-16)`, `4px` → `var(--space-2xs)`, `99px` → `var(--radius-full)`, `1px` → `var(--border-width-2xs)`, `12px` icon → `var(--size-icon-xs)`, `0.2s` → `var(--transition-base)`).
*   Left a comment on any value kept hardcoded because no primitive matched (e.g., `/* no 10px spacing primitive */`).

**Learnings:**
1.  **Do the primitive audit as part of every token migration pass** — not as a separate follow-up. After mapping colors and typography, immediately sweep for hardcoded geometry values.
2.  **Three files, three categories:** Colors → `colors.css`. Typography → `typography.css`. Everything else (spacing, sizing, radius, borders, transitions) → `primitives.css` Layer 2 aliases.
3.  **Hardcoded values need a comment:** When no primitive matches, leave an inline comment (e.g., `0 6px; /* no 6px spacing primitive */`). This makes future audits instant — any value without a comment is a candidate for tokenisation.
4.  **`--height-*` doubles as line-height for fixed-height components:** For components where `line-height` must exactly match `height` (like badges and small lozenges), reuse the same `--height-*` token for both properties.

## Use Case: Icon Placeholder Integration (Lozenge Close Icon)

**What was wrong:**
*   Lozenge close icons used bare inline `<svg>` elements with hand-drawn paths (`stroke="currentColor"`) directly inside the component markup.
*   No reuse of the icon-placeholder component — the icon was bespoke per component.
*   Inline SVGs made the HTML noisy (4 lines of SVG per icon × 48 variants = 192 lines of icon markup).

**What was done:**
1.  Replaced all 48 bespoke inline SVGs with the **icon-placeholder component** (Basic / 01 variant) wrapping the `Close_thick.svg` path data as an inline `<svg>` with `fill="currentColor"`:
    ```html
    <span class="lozenge-close">
        <span class="icon-placeholder">
            <svg viewBox="0 0 16 16" fill="none">
                <path d="…" fill="currentColor"/>
            </svg>
        </span>
    </span>
    ```
2.  Updated `.lozenge-close` CSS to target `.icon-placeholder > svg` and set `fill: currentColor`. The icon now inherits the lozenge's `color` property directly — white on solid dark backgrounds, coloured text on outline variants — all driven by existing color tokens.
3.  Since the Figma icon size (12px) doesn't match any icon-placeholder size class, used bare `.icon-placeholder` and set dimensions from lozenge CSS: `width/height: var(--size-icon-xs)`.
5.  Added `<link>` for `icon-placeholder.css` in `lozenge.html`.

**Learnings:**
1.  **Always use icon-placeholder for icons.** Never embed bare `<svg>` or `<img>` directly inside a component. The icon-placeholder provides consistent sizing, alignment, and a standard wrapper for the design system.
2.  **Inline `<svg>` + `fill="currentColor"` for colour adaptation.** When an icon must change colour per variant (e.g., white on dark solid backgrounds, coloured on outline), use inline `<svg>` with `fill="currentColor"` so the icon inherits the parent's `color` property — which is already set via color tokens. Never use hardcoded fill colours or CSS `filter` hacks. Reserve `<img>` for icons that are always one fixed colour.
3.  **Custom icon sizes:** When the Figma icon dimensions don't match any icon-placeholder size class (xs/sm/md/lg), omit the size class and control dimensions from the consuming component's CSS, targeting `.icon-placeholder > svg` or `.icon-placeholder > img`.

