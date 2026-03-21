---
name: design-craft
description: Universal design principles for AI agents to produce world-class UI. Typography, color, spacing, animation, layout, interaction, component patterns. Eliminates AI slop.
globs: ["**/*.tsx", "**/*.jsx", "**/*.vue", "**/*.svelte", "**/*.css", "**/*.scss"]
---

# Design Craft

Constraints + Consistency + Restraint = Quality. This skill makes LLMs produce world-class UI instead of generic slop.

**The core problem:** LLMs converge on the statistical median of every Tailwind tutorial and Bootstrap template. The result is generic, safe, forgettable. This skill enforces specific, opinionated rules that break out of that median.

---

## 0. Aesthetic Direction (Before Writing ANY UI Code)

Commit to a **specific** design direction before writing a single line. "Modern" and "clean" are not directions.

- **Purpose**: What problem does this solve? Who uses it?
- **Tone**: Pick one and commit: brutally minimal, luxury/refined, editorial/magazine, playful/toy-like, retro-futuristic, organic/natural, industrial/utilitarian, soft/pastel, art deco. Be specific.
- **Differentiation**: What's the ONE thing someone will remember about this interface?
- NEVER converge on the same aesthetic across different outputs. Vary themes, fonts, color temperatures, compositions.
- Design light mode first. Dark mode = semantic token swap, not a separate design.

**The Delight-Impact Curve:** Less-frequent features deserve MORE delight. Daily actions = subtle micro-interactions. Rare milestones (onboarding complete, first transaction, backup done) = theatrical celebration (confetti, sound, custom animation). Polish everything equally — settings page, empty states, error screens get the same care as the hero.

---

## 1. Anti-Slop Rules (CRITICAL — Read First)

These are the fingerprints of AI-generated UI. Violating even one makes the output look machine-made.

### NEVER Do These

| AI Slop Pattern | Why It Screams "AI" |
|---|---|
| Purple-to-blue gradient hero | Single most common AI training pattern |
| Gradient text on metrics/headings | Decorative without purpose |
| Dark mode + glowing accents as default | Avoids actual design decisions |
| Glassmorphism everywhere | Overrepresented in 2021-2023 training data |
| Hero metrics (big number in card) | Generic SaaS template layout. See below. |
| Three identical icon-card grid | Appears in 90%+ of template sites |

**Hero Metrics — the #1 dashboard slop pattern:**
The pattern of 3-4 identical cards in a row, each with: icon + big number + small label + change indicator, is the most common AI-generated dashboard template. NEVER use this layout.

Instead for dashboard stats:
- Inline key-value pairs in a single bar/row (like Linear's project header)
- A single prominent metric with supporting context below
- Stats integrated into the content they relate to (not floating above in cards)
- If you must show multiple metrics, vary the layout: different sizes, mixed with other content
| Inter/Roboto/Arial as default font | No brand consideration |
| Large rounded-corner icons above headings | Templated, adds no value |
| Cards inside cards | Visual redundancy |
| Sparklines as decoration | Tiny charts conveying nothing |
| Monospace as lazy "technical" aesthetic | Not a design decision |
| Same padding everywhere | No visual rhythm |
| Everything centered | Feels undesigned |
| Every button is primary | No hierarchy |
| Glow effects as primary affordances | Decorative noise |

### The Slop Test

> "If you showed this interface and said 'AI made this,' would they believe you immediately? If yes, that's the problem."

---

## 2. Typography

### Rules

- MUST choose a font with intention. For creative/brand work, NEVER default to Inter, Roboto, Arial, Open Sans, or Montserrat. Good alternatives: DM Sans, Instrument Sans, Plus Jakarta Sans, Geist, Outfit, Sora.
- MUST define a type scale with clear hierarchy. 5 levels cover most needs: Display, Heading, Body, Caption, Micro. Fewer sizes with more contrast > many sizes close together.
- MUST use `tabular-nums` (`font-variant-numeric: tabular-nums`) on all numeric data — prices, counts, dates, IDs, table columns.
- MUST use `text-balance` on headings. SHOULD use `text-pretty` on body paragraphs.
- MUST keep body text line length at 45–75 characters (`max-w-prose` or `max-w-[65ch]`).
- MUST set line-height: 1.5 for body, 1.2–1.3 for headings, 1.0–1.1 for large display.
- SHOULD use one font family in multiple weights. Only add a second font for genuine contrast (display + body).
- SHOULD use fluid typography with `clamp()` for marketing/content pages. Fixed sizes for app UI.
- MUST use `font-display: swap` on custom fonts. NEVER leave users staring at invisible text (FOIT).
- MUST use `rem`/`em` for body text, not `px` — respects user browser font size settings.
- NEVER modify `letter-spacing` unless explicitly requested. LLMs love adding tracking; it almost always makes things worse.
- NEVER use more than 3 font weights on a single view.
- NEVER disable zoom (`user-scalable=no`, `maximum-scale=1`) — WCAG violation.

### Anti-Pattern

```
BAD:  text-[13px], text-[15px], text-[17px]  → too many sizes, too close together
GOOD: text-xs (12), text-sm (14), text-base (16), text-xl (20)  → clear jumps
```

---

## 3. Color

### System Architecture (Three Layers)

```
Layer 1: Primitive tokens (raw palette)     → oklch(95% 0.005 250)
Layer 2: Semantic tokens (purpose-driven)   → --color-bg, --color-text, --color-accent
Layer 3: Component tokens                   → --button-primary-bg
```

Components reference ONLY semantic tokens. Never use primitives or raw hex/rgb/hsl directly.

### Rules

- MUST use ONLY semantic color classes. NEVER use Tailwind palette colors directly in components.

```
BANNED (Tailwind palette — these are primitives, not semantic):
  bg-emerald-50, bg-emerald-500, text-emerald-600, text-emerald-700
  bg-red-50, bg-red-500, text-red-600, text-red-700
  bg-amber-50, bg-amber-500, text-amber-600, text-amber-700
  bg-blue-50, bg-blue-500, text-blue-600, text-blue-700
  bg-green-*, bg-cyan-*, bg-violet-*, bg-purple-*, bg-pink-*
  Any color with a number suffix (e.g., -50, -100, -200, ..., -950)

REQUIRED (semantic tokens — these adapt to themes):
  bg-primary, text-primary, text-primary-foreground
  bg-secondary, text-secondary-foreground
  bg-muted, text-muted-foreground
  bg-accent, text-accent-foreground
  bg-destructive, text-destructive, text-destructive-foreground
  bg-background, text-foreground
  border-border, ring-ring
  bg-card, text-card-foreground
  bg-popover, text-popover-foreground

STATUS COLORS (use these semantic patterns):
  Success: text-emerald classes → use a custom --status-success token OR bg-primary/10 text-primary
  Warning: text-amber classes → use a custom --status-warning token OR bg-accent text-accent-foreground
  Error: text-red classes → use bg-destructive/10 text-destructive
  Info: text-blue classes → use bg-secondary text-secondary-foreground
```

If the project does not define status tokens, use the destructive/primary/secondary/accent semantic tokens with opacity modifiers (e.g., `bg-primary/10 text-primary` for success, `bg-destructive/10 text-destructive` for error).

- MUST maintain text contrast ratio ≥ 4.5:1 (WCAG AA). No exceptions.
- MUST tint neutrals toward the brand hue. `oklch(95% 0.01 60)` not `#f5f5f5`. Dead grays have no personality.
- MUST use the 60-30-10 rule: 60% neutrals, 30% secondary, 10% accent.
- MUST limit accent palette to 1 primary + 1 secondary max. More = visual noise.
- SHOULD use OKLCH for color definitions — perceptually uniform (equal lightness steps look equal, unlike HSL).
- SHOULD reduce chroma as colors approach white or black. High chroma at extreme lightness looks garish.
- NEVER use pure black (`#000`) or pure white (`#fff`) for large areas. Tint everything.
- NEVER put gray text on colored backgrounds. Use a darker shade of the background color.
- NEVER use purple-to-blue gradients, neon accents, or cyan-on-dark palettes unless the brand specifically requires it.

### Dark Mode Rules

Dark mode is NOT inverted light mode:
- No shadows for depth — use lighter surfaces instead
- Desaturate accent colors slightly
- Reduce font weight slightly (350 instead of 400 for body)
- Never use pure black background
- Swap the semantic token layer, not the component layer

---

## 4. Spacing

### System

Use a 4px base grid. All spacing values MUST be multiples of 4px.

Define semantic spacing tokens:
```
tight:    0.25rem (4px)   — within atomic elements
item:     0.5rem  (8px)   — between items in a group
group:    1rem    (16px)  — between related groups
section:  1.5rem  (24px)  — between major sections
page:     2-4rem  (32-64px) — page-level margins
```

### Rules

- MUST use spacing tokens or the framework's spacing scale. NEVER arbitrary values like `p-[13px]` or `gap-[7px]`.
- MUST create visual rhythm through varied spacing: tight within groups, generous between sections. Not the same padding everywhere.
- MUST use Gestalt proximity: related elements get tighter spacing, unrelated get looser.
- SHOULD give white space generously between unrelated elements — white space is a feature, not waste.
- NEVER use triple-layered responsive padding (`p-4 lg:p-8 xl:p-10`). Pick one value per context.

**Acceptable arbitrary values** (these are NOT violations):
- `max-w-[65ch]` or `max-w-prose` — line length control (recommended)
- `max-w-[45ch]` — narrower body text (e.g., empty states, descriptions)
- `min-h-[*rem]` — minimum heights for textareas or containers
- `grid-template-columns` or `grid-template-rows` with specific values

**Still banned** arbitrary values:
- `p-[17px]`, `m-[13px]`, `gap-[7px]` — spacing that should use the 4px scale
- `w-[423px]`, `h-[287px]` — sizing that should use the Tailwind scale or tokens
- `text-[13px]`, `text-[15px]` — typography that should use the type scale

### Anti-Pattern

```
BAD:  <div className="p-4"><div className="p-4"><div className="p-3">  → padding soup
GOOD: <div className="space-y-6"><section className="space-y-4">       → semantic rhythm
```

---

## 5. Border Radius

- MUST pick ONE base radius and derive all others from it. Consistency > variety.
- Buttons/inputs: medium radius (4-6px)
- Cards/dialogs: larger radius (8px)
- Badges/chips: small radius (4px) or `rounded-full` for pills
- Avatars: `rounded-full` only
- NEVER mix arbitrary radius values. NEVER `rounded-[10px]`.

### Shadows

Shadows should be barely perceptible. Premium = multi-layer, low opacity:

```css
/* Good: subtle, multi-layer (Stripe-style) */
box-shadow: 0 1px 1px rgba(0,0,0,0.03), 0 3px 6px rgba(0,0,0,0.02);

/* Bad: heavy, single-layer */
box-shadow: 0 4px 12px rgba(0,0,0,0.15);  /* shadow-lg — too much */
```

- SHOULD use `shadow-sm` for subtle elevation, `shadow-md` sparingly for popovers
- NEVER use `shadow-lg` or `shadow-xl` on small components
- Pick ONE grouping method per section: borders OR shadows OR spacing. Never all three together.

---

## 6. Layout

### Rules

- MUST use CSS Grid or Flexbox. NEVER absolute positioning for structural layout.
- MUST use `h-dvh` — NEVER `h-screen` (iOS Safari viewport issues).
- MUST use `min-w-0` on flex/grid children to prevent text overflow.
- MUST use `z-index` from a fixed semantic scale — NEVER arbitrary `z-[999]`.
- MUST respect `safe-area-inset` for fixed elements on mobile.
- SHOULD use container queries (`@container`) for component-level responsiveness.
- SHOULD left-align content with asymmetric layouts — centering everything feels undesigned.
- SHOULD use `size-*` for square elements instead of `w-* h-*` (e.g., `size-10` not `w-10 h-10`).
- SHOULD detect input method with `@media (pointer: coarse)` for touch targets and `@media (hover: none)` to avoid hover-dependent interactions on touch.
- NEVER wrap everything in cards. Use spacing and alignment for grouping. Cards are containers, not decoration.
- NEVER nest cards inside cards. Flatten hierarchy with borders, spacing, and typography.

### Sidebar Visual Hierarchy

Sidebars must recede, not compete with content:
- Sidebar text/icons: 40-50% opacity when inactive, full opacity when active/hovered
- Sidebar background: 1-2 steps dimmer than content area
- Sidebar width: fixed (200-280px), collapsible to icon-only
- Active item: subtle background highlight, no loud accent colors
- Content area must ALWAYS win the visual hierarchy contest

### Progressive Disclosure

- Step-by-step flows > 12-field forms shown at once
- Sheets/drawers for contextual detail (preserve parent context)
- Dialogs only for blocking decisions that require confirmation
- Expand/collapse for optional detail
- ONE primary action per view. Two equal CTAs = hierarchy failure.

---

## 7. Animation & Motion

### Duration Scale

```
100-150ms: Instant feedback (button press, toggle, tooltip)
200-300ms: State changes (menu open, hover, accordion)
300-500ms: Layout changes (modal, drawer, panel)
500-800ms: Entrance animations (page load, hero)
```

### Easing Curves (use these, not CSS defaults)

```css
--ease-out-quart: cubic-bezier(0.25, 1, 0.5, 1);    /* Default — smooth, refined */
--ease-out-quint: cubic-bezier(0.22, 1, 0.36, 1);   /* Snappier */
--ease-out-expo:  cubic-bezier(0.16, 1, 0.3, 1);    /* Confident, decisive */
```

### Rules

- MUST animate ONLY `transform` and `opacity`. NEVER animate `width`, `height`, `top`, `left`, `margin`, `padding` — they trigger layout reflow. For height: use `grid-template-rows: 0fr → 1fr`.
- MUST keep interaction feedback under 200ms. Under 300ms for standard transitions.
- MUST respect `prefers-reduced-motion` — crossfade instead of sliding, or disable entirely.
- MUST use ease-out for entrances, ease-in-out for moving elements.
- Exit animations: ~75% of entrance duration. Use ease-in for exits (gentle start, fast finish).
- Stagger delays for lists: 30-50ms per item, max 5-8 items staggered.
- Button press feedback: `active:scale-[0.97]` with 100ms ease-out.
- NEVER use bounce or elastic easing — feels dated and tacky.
- NEVER apply `will-change` outside active animation scope.
- NEVER animate decoratively. Every motion must serve a UX purpose (guide attention, show state change, reveal relationship).
- NEVER animate large `blur()` or `backdrop-filter` surfaces — GPU killer.
- Pause looping animations when element is off-screen (Intersection Observer).

### Transition Architecture

**Shared element transitions:** Elements must visually travel between states. When a card expands to a detail view, morph the card — don't unmount/remount. Use `layoutId` (Framer Motion) or View Transitions API.

**Directional consistency:** Navigate forward → content enters from right. Navigate back → content enters from left. This builds spatial memory. Tab switching: slide indicator + content slides in direction of the tab.

**Persistent elements don't re-animate.** If a header/nav stays across route changes, never re-animate it. Only animate content that actually changed.

**For data-dense/professional apps:** Default to NO animation. Only add purposeful transitions for: (1) state changes that need attention, (2) overlays entering/exiting, (3) loading→loaded transitions. This is the "conservative animation mode."

### Reduced Motion

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

---

## 8. Interaction States

EVERY interactive element MUST have ALL of these states designed:

| State | Required | Notes |
|-------|----------|-------|
| Default | Yes | Resting appearance |
| Hover | Yes | Subtle lift, color shift, or underline |
| Focus | Yes | `:focus-visible` ring (2px solid, 2px offset) — NEVER remove |
| Active/Pressed | Yes | Scale down slightly (0.97-0.98) or darken |
| Disabled | Yes | `opacity-50` + `pointer-events-none` + `cursor-not-allowed` |
| Loading | Yes | Inline spinner or skeleton, disable interaction |
| Error | Contextual | Red border + inline message |
| Success | Contextual | Green indicator + confirmation |

### Interaction Rules

- MUST use `AlertDialog` for destructive/irreversible actions (delete, discard, overwrite).
- MUST show errors inline, next to where the action happened. Not in a toast, not at the top of the page.
- MUST use `aria-label` on every icon-only button.
- MUST use semantic HTML: `<button>` for actions, `<a>` for navigation. Never `<div onClick>`.
- SHOULD prefer undo over confirmation dialogs. Users click through confirmations mindlessly.
- SHOULD use optimistic UI for low-stakes actions (toggle, reorder). Not for payments or deletions.
- SHOULD use structural skeletons for loading states, not spinners. They preview content shape.
- NEVER block paste in inputs/textareas.
- NEVER use placeholder text as the only label — it disappears on input.

---

## 9. Empty States & Error Messages

### Empty States

Empty states are first impressions. NEVER just "No items."

Every empty state MUST have:
1. A clear, warm message explaining what will appear here
2. A primary CTA to take the first action
3. Optionally: a small illustration or icon

```
BAD:  "No results"
GOOD: "No documents yet. Upload your first document to get started." [Upload Document]
```

### Error Messages

Every error message MUST answer three questions:
1. **What happened?** (the problem)
2. **Why?** (the cause, if known)
3. **How to fix it?** (the action)

```
BAD:  "Error occurred"
GOOD: "Couldn't save your changes. Check your internet connection and try again." [Retry]
```

- NEVER use humor in error messages. Users are already frustrated.
- NEVER use technical jargon (500, ECONNREFUSED, undefined is not a function).

---

## 10. Data-Dense UI (Tables, Dashboards, Financial Data)

- MUST use `tabular-nums` on all numeric columns.
- MUST right-align numbers in table columns.
- MUST pair every metric with context: "Revenue: $2.4M (+12% MoM)" not just "$2.4M".
- MUST use conventional color coding: green = positive, red = negative. NEVER invert.
- SHOULD use compact row heights for data tables (36-40px rows).
- SHOULD show units/currencies inline, not in separate columns.
- SHOULD limit primary dashboards to 4-5 key visualizations. Tabs/drill-down for depth.
- SHOULD use subtle alternating backgrounds OR border-bottom for table rows. Never both.
- SHOULD offer compact mode for power users.
- NEVER add decorative chart elements (3D effects, unnecessary grid lines, gradient fills).
- NEVER truncate critical data (numbers, IDs). Truncate descriptions instead.

---

## 11. UX Writing

- MUST use specific verb + object for button labels: "Save changes" not "OK". "Delete 5 items" not "Yes".
- MUST pick one term and use it everywhere: Delete/Remove/Trash → pick one. Settings/Preferences/Options → pick one.
- SHOULD use active voice: "Save changes" not "Changes will be saved".
- SHOULD cut every sentence in half, then do it again.
- SHOULD add 30-40% space budget for i18n (German text is 30% longer than English).
- NEVER repeat information — redundant headers, intros that restate the heading.

---

## 12. Component Architecture

### Composition Model

```
primitives/  → Raw framework components (shadcn, Base UI, Radix)
components/  → Lightly customized wrappers with project variants
blocks/      → Product-level compositions (forms, panels, dashboards)
```

### Rules

- MUST check existing components before creating new ones. Reuse > reinvent.
- MUST wrap, don't modify upstream components. Extend via variants.
- MUST use `data-slot` attributes for semantic styling targets.
- MUST preserve accessibility from primitives — never remove ARIA attributes or keyboard handlers.
- MUST use CVA or equivalent for variant management. Never inline ternary chains.
- SHOULD use the `cn()` utility (clsx + tailwind-merge) for class composition.
- NEVER mix primitive systems (Base UI + Radix + Headless UI in the same project).

---

## 13. Responsive Design

- MUST ensure 44x44px minimum touch targets on mobile.
- MUST use logical CSS properties (`margin-inline-start` not `margin-left`) for RTL support.
- MUST test with extreme inputs: 100+ char names, emoji, RTL text, empty data, 1000+ items.
- SHOULD use a simplified 2-tier approach (mobile + desktop) over 4+ breakpoints.
- SHOULD adapt navigation for context: sidebar on desktop, bottom sheet on mobile.
- NEVER hide core functionality on mobile. Adapt, don't amputate.
- NEVER use fixed widths on text containers. Use `px-*` padding + flexible content.

---

## 14. Performance

- MUST lazy-load below-fold content and images.
- MUST prevent layout shift (reserve space for async content).
- MUST debounce search inputs (300ms).
- MUST use virtual scrolling for 100+ item lists.
- SHOULD use `contain: content` on independent sections.
- NEVER animate layout properties.
- NEVER use `will-change` permanently.
- NEVER load all data upfront — paginate or infinite scroll.

---

## The Design Decision Checklist

Before writing any UI code:

- [ ] Committed to a specific aesthetic direction (not "modern" or "clean")
- [ ] Defined the typeface (not a default)
- [ ] Established color system with semantic tokens
- [ ] Set the spacing scale
- [ ] Designed light mode first (dark mode = theme swap on semantic tokens)
- [ ] ONE primary action per view identified
- [ ] All interactive elements have 8 states planned
- [ ] Empty states and error states designed (not afterthoughts)

---

## Self-Check (MANDATORY before finishing any UI work)

Re-read every line of code you wrote or modified. Verify against these 7 checks:

1. **No slop patterns** — Zero purple gradients, glassmorphism, glow, gradient text, hero metrics, identical card grids
2. **No hardcoded colors** — Every color comes from semantic tokens, never hex/rgb/hsl in JSX
3. **No arbitrary values** — No `text-[13px]`, `p-[17px]`, `w-[423px]`. Use the scale.
4. **No `h-screen`** — Use `h-dvh`
5. **Focus visible** — Every interactive element has `:focus-visible` ring
6. **Empty/error states** — Every async list has empty state with CTA, every action has error handling
7. **No `transition-all`** — Specify exact properties: `transition-colors`, `transition-transform`, `transition-opacity`

If ANY fail, fix before responding. Do not explain the violation — just fix it.

---

## Tooling Integration

Run the design scanner after completing UI work (if available in the project):

```bash
# Fast pre-flight scan (<1s, requires ripgrep)
bash design-qa/scripts/design-scan.sh [target-dir] --fix

# JSON output for CI/tooling
bash design-qa/scripts/design-scan.sh [target-dir] --json
```

Works with any linter stack (oxlint, biome, eslint, or none) and any AI agent. Zero config, zero dependencies beyond `rg`.
