# broadsheet-ui

The **Broadsheet** design system as one importable stylesheet + a Tailwind v4 token preset. Newsprint set for the web: near-black Source Serif 4 on paper white, with process **cyan** and **magenta** used small and deliberately, like spot colour. Hierarchy comes from the serif scale and negative space — not rules or boxes.

Shared by the **personal-finance** (Vite/React) and **todo** (Next.js) apps so they render as one system. Ships **light + dark**. See [`design-readme.md`](./design-readme.md) for the full design guidance and [`theme.json`](./theme.json) for the machine-readable token record.

## Install (git dependency)

No npm registry publish — install straight from GitHub:

```bash
npm install github:obad2015/broadsheet-ui
```

Pin to a tag/commit for reproducible builds, e.g. `github:obad2015/broadsheet-ui#v0.1.0`.

This pulls in `@fontsource/source-serif-4` (self-hosted fonts, no CDN) as a dependency. `tailwindcss` is an optional peer (v4) — you only need it if you use the preset's utilities.

## Consume

Both apps drive their CSS through Tailwind v4. Add **one import** to your CSS entry, after Tailwind:

```css
/* Vite: src/index.css   ·   Next.js: app/globals.css */
@import "tailwindcss";
@import "broadsheet-ui/styles.css";
```

`styles.css` bundles everything:

- the **Tailwind token preset** (`@theme` — so `bg-accent`, `text-bs-ink`, `font-serif`, `bg-primary`, … resolve),
- the **self-hosted Source Serif 4** fonts (`@fontsource/source-serif-4`, weights 400/400-italic/600) and the **self-hosted Tajawal** Arabic face (`@fontsource/tajawal`, weights 400/500/700),
- the **light + dark** themes,
- the **canonical component classes** (`.btn` `.tag` `.field`/`.input` `.card` `.nav` `.table` `.dialog` `.halftone`),
- the **finance compat layer** (`.bs-*` classes + `--color-bs-*` tokens).

Tokens/utilities only (no component classes, no fonts):

```css
@import "tailwindcss";
@import "broadsheet-ui/preset";
```

### Fonts

Source Serif 4 (Latin) and Tajawal (Arabic) are both imported by `styles.css` automatically — nothing else to do. Works in both Vite and Next because `@fontsource` ships plain CSS + font files that both bundlers resolve from `node_modules`.

**Arabic:** **Tajawal** (`--font-arabic`, weights 400/500/700) is now bundled and is the default face applied under `html[dir="rtl"]` — RTL consumers get it for free, no extra install. Amiri is no longer the default; `--font-amiri` is kept as a **compat alias of `--font-arabic`**, so any markup still referencing `var(--font-amiri)` now renders Tajawal. LTR/English-only apps (e.g. todo) are unaffected — the Arabic subset only activates on Arabic glyphs.

## Light / dark contract

Aligned with the finance app:

- **Light is the default** (the canonical Broadsheet palette).
- **Dark** is opted into with `data-scheme="dark"` on `<html>`:
  ```html
  <html data-scheme="dark">
  ```
  Also auto-applies via `prefers-color-scheme: dark` **when no `data-scheme` attribute is set yet** (SSR / pre-hydration / tests).
- Stamp `data-scheme` on `<html>` **before first paint** (an inline script in `index.html` / the Next.js root layout) to avoid a flash of the wrong theme. Persist the user's choice (e.g. `localStorage.colorScheme`).

Dark overrides the same custom-property names as light, so **every** Tailwind utility and component class flips automatically — no `dark:` variants needed for Broadsheet tokens. Base dark roles use the finance dark palette (paper `#141209`, ink `#ECE7DA`, cyan `#37C7D4`, magenta `#FF61A2`); the 100–900 ramps are re-derived in OKLCH on the dark ground (100 = darkest tint near the ground … 900 = lightest).

## Token & class API

### Tokens (CSS custom properties / Tailwind utilities)

| Token | Tailwind utility | Light | Dark |
| --- | --- | --- | --- |
| `--color-bg` | `bg-bg` | `#f3f2f2` | `#141209` |
| `--color-surface` | `bg-surface` | `#eae9e9` | `#1b1810` |
| `--color-text` | `text-text` | `#201e1d` | `#ece7da` |
| `--color-accent` | `*-accent` | `#0088b0` | `#37c7d4` |
| `--color-accent-2` | `*-accent-2` | `#d6006c` | `#ff61a2` |
| `--color-divider` | `border-divider` | ink 16% | ink 16% |
| `--color-neutral-{100..900}` | `*-neutral-500` … | ramp | ramp (warm) |
| `--color-accent-{100..900}` | `*-accent-500` … | ramp | ramp (OKLCH) |
| `--color-accent-2-{100..900}` | `*-accent-2-500` … | ramp | ramp (OKLCH) |
| `--font-serif` | `font-serif` | Source Serif 4 | — |
| `--font-arabic` (`--font-amiri` alias) | — | Tajawal | — |

Spacing/radius/shadow are **not** injected into Tailwind's scales (so your `p-4`/`rounded-lg` are untouched). They live as `var(--space-{1,2,3,4,6,8})`, `var(--radius-{sm,md,lg})`, `var(--shadow-{sm,md,lg})` for the component classes and arbitrary values (`p-[var(--space-4)]`).

### Canonical component classes

`.btn` (+ `-primary` `-secondary` `-ghost` `-icon` `-block`) · `.tag` (+ `-accent` `-accent-2` `-neutral` `-outline`) · `.field`+`label`, `.input`, `.radio`+`.dot`, `.seg`+`.seg-opt` · `.card` (+ `-kicker` `-title` `-body` `-meta`), `.elev-sm/md/lg` · `.nav`+`.nav-brand` · `.table` · `.dialog-backdrop`+`.dialog` · `.hr` · `.halftone`.

### Compat layer (`.bs-*`, `--color-bs-*`)

Finance's existing namespace, mapped onto the canonical tokens so its current markup keeps working. Full list of classes: masthead/nav, `.bs-btn*`, `.bs-tag*`, `.bs-chip*`, `.bs-segmented*`, `.bs-card`, `.bs-table`/`.bs-th`/`.bs-td`, `.bs-banner*`, `.bs-lede*`, `.bs-stat-band`/`.bs-stat-*`, `.bs-chart-*`, `.bs-field`/`.bs-label`/`.bs-hint`, `.bs-input*`/`.bs-select`, `.bs-panel*`, `.bs-modal-*`, `.bs-progress-track`, `.bs-chip-ref`, `.lbl`.

Token mapping (`--color-bs-*` → canonical):

| `--color-bs-*` | mapped to | Dark value |
| --- | --- | --- |
| `paper` | `--color-bg` | `#141209` |
| `surface` | `--color-surface` | `#1b1810` |
| `ink` | `--color-text` | `#ece7da` |
| `ink-2` | `--color-neutral-700` | `#b8b2a2` |
| `faint` | `--color-neutral-500` | `#8b8574` |
| `rule` | `--color-neutral-200` | `#2c2819` |
| `rule-2` | `--color-neutral-300` | `#3f3a28` |
| `income-text` / `income-mark` | `--color-accent` | `#37c7d4` |
| `shortfall-text` / `shortfall-mark` | `--color-accent-2` | `#ff61a2` |

The **dark** compat values are byte-identical to finance's current dark palette. The **light** values shift slightly to the canonical Broadsheet hues (e.g. income cyan `#0E7C86 → #0088b0`, rule `#E5E1D5 → #eae7e7`) — see the reconciliation note in the adoption plan.

## What's in the box

```
styles.css        full sheet: preset + fonts + light/dark + components + compat
preset.css        Tailwind v4 @theme token preset (tokens/utilities only)
theme.json        machine-readable token record (light + dark + compat map)
design-readme.md  the designer's Broadsheet guidance (direction, do/don't)
```

## Versioning

`0.1.0`. Breaking token/class changes bump the minor while pre-1.0. Consumers should pin to a tag or commit in their git dependency spec.
