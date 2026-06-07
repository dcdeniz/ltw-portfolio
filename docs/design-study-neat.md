# Design Study — neat.is

Reference study of the NEAT marketing site, to inform the LTW portfolio/social-links page.
Conducted 2026-06-07 against the live site (`https://neat.is`, Astro build).

---

## 1. Overall character

Editorial-meets-terminal. The site reads like a typeset essay interrupted by a command line:
literary serif display type ("*Architecture is all you need*") against pure black, with
monospace micro-labels doing all the wayfinding. No color, no shadows, no rounded cards —
structure is communicated almost entirely with **1px hairline rules** and whitespace.

Tone of voice: technical but poetic. Lowercase mono for UI chrome (`github`, `articles`,
`$ npx neat.is`), italic serif for emphasis ("Agents that *know*, not guess").

## 2. Color palette

Strictly monochrome. Four working values, defined as CSS custom properties:

| Token | Value | Use |
|---|---|---|
| `--bg` | `#000000` | Page background |
| `--fg` | `#ffffff` | Primary text, active borders, primary button fill |
| `--fg-muted` | `#888888` | Secondary text, eyebrows, nav links, hover-out states |
| `--rule` | `#333333` | All hairline borders, dividers, resting button borders |

Supporting values:
- Near-black panels: `#050505` / `#0a0a0a` with a faint white radial gradient
  (`radial-gradient(circle at 50% 40%, rgba(255,255,255,.04), transparent 70%)`) — the only
  "lighting" on the page.
- White at very low alpha for surfaces: `#ffffff08`–`#ffffff0a` (code pills, install pill).
- No accent hue anywhere. `--accent` exists but is set to white.

## 3. Typography

Three Google Fonts, each with a strict role:

| Font | Role | Treatment |
|---|---|---|
| **Cormorant Garamond** (300–700 + italics) | Display: headlines, section titles, stat numbers, quotes, footer mark | Weight 300 for big sizes, italic `em` spans for emphasis, tight `line-height: 1.05–1.2`, slight negative tracking (`-.01em`) on hero |
| **EB Garamond** (400–700 + italics) | Body copy, form inputs | `1rem` / `line-height: 1.7` |
| **DM Mono** (300–500) | All UI chrome: nav, buttons, eyebrows, labels, code, links | Small (`.62–.82rem`), wide tracking (`.08–.22em`), `lowercase` for actions, `UPPERCASE` for eyebrows/labels |

Key facts:
- Base: `html { font-size: 18px }` — generous for a serif body.
- Hero headline: `clamp(2.4rem, 5.5vw, 5.2rem)`, weight **300**, `max-width: 18ch`.
- Section heads: `clamp(1.8rem, 3.4vw, 2.8rem)`, weight 400, italic `em` inside.
- The signature pairing: a tiny uppercase DM Mono **eyebrow** (`.62rem`, `letter-spacing: .2em`,
  muted gray) sitting above a large light-weight Cormorant headline.
- Stat numbers: Cormorant 300, `tabular-nums`, up to `3rem`.
- Big serif numerals used as ornaments (`.howit-num`: italic 300 `2.2rem` in muted gray).

## 4. Layout & structure

- **Full-bleed sections separated by 1px `#333` rules** — every `section`, `nav`, and `footer`
  carries `border-bottom: 1px solid var(--rule)`. The page is a vertical stack of ruled bands.
- Page padding token: `--page-pad: 4rem` desktop → `1.6rem` mobile.
- Section rhythm: `5–6.5rem` vertical padding per band.
- Internal grids also use rules instead of gaps: 3-col "how it works" and 4-col stats rows use
  `border-left` between cells (`.howit-step + .howit-step { border-left: 1px solid var(--rule) }`).
- Definition-list pattern: two-column grid with a fixed mono label column
  (`grid-template-columns: 11rem 1fr`), rows separated by top borders — used for stack
  categories, modal metadata.
- Hero: two-column `1.05fr / .95fr` split, copy left, square bordered "graph frame" right.
- Final CTA: centered, oversized (`clamp(2.2rem, 5vw, 4rem)`).
- **No border-radius** except tiny `2–3px` on code pills, and circles for status dots/play buttons.

## 5. Components & patterns

- **Buttons** (`.btn`): DM Mono `.72rem`, lowercase, `.7rem 1.2rem` padding, square,
  1px `#333` border → border turns white on hover. Primary variant inverts: white fill,
  black text.
- **Links**: serif body links are white with a `1px #333 bottom border` that brightens to
  white on hover (`transition: border-color .18s ease`) — never browser underlines, never color.
- **Install pill**: `$ npx neat.is` — mono, faint white-alpha background, 1px border, 3px
  radius, click-to-copy. The terminal command *is* the CTA.
- **Code blocks** (`.prod-code`): DM Mono `.74rem`, `#ffffff08` bg, 1px border, `pre` whitespace.
- **Inline code**: `.78em` mono, `#ffffff0a` bg, 1px border, 2px radius.
- **Status dot**: 6px white circle with a slow pulse (`livePulse 2.6s ease-in-out infinite`).
- **Forms**: no boxes — serif inputs with only a bottom border (`#333` → white on focus).
- **Logo**: a 3D flipping letter built from Cormorant 300 glyphs (`logoSpin`/`logoFlip`
  keyframes) — the one playful moment on the page.
- **Imagery**: essentially none; photos (modal) get `grayscale(.15) contrast(1.05)`.
  Visuals are inline SVG node-graphs with mono labels.

## 6. Motion

Minimal and slow:
- Universal `transition: ... .18s ease` on color/border-color — nothing moves, only brightens.
- Ambient loops only: logo flip cycle, live-status pulse, a scanline drift in the graph frame.
- No scroll-triggered animation, no parallax, no entrance transitions.

## 7. Responsive behavior

Two breakpoints: `900px` and `760px`.
- Multi-column grids collapse to single column; cell `border-left` dividers are removed and
  rows fall back to `border-bottom` separation.
- `--page-pad` drops 4rem → 1.6rem; `html` stays 18px.
- Type scales fluidly via `clamp()` — no per-breakpoint font sizes needed.

## 8. Voice & content patterns

- Headline formula: short declarative serif statement with one italicized word.
- Eyebrow → headline → 1–2 sentence serif paragraph → mono link/CTA.
- Lowercase mono for anything interactive; uppercase mono for anything taxonomic.
- Footer tagline in italic serif, muted.
- Contact surfaces real addresses (`deniz@neat.is`, `info@neat.is`).

---

## 9. Translation to the LTW social-links page

A one-screen, mobile-first page can borrow the system almost verbatim:

1. **Palette**: pure black bg, white text, `#888` secondary, `#333` hairlines. No color.
2. **Type**: Cormorant Garamond 300 (+italic em) for the name/headline; DM Mono lowercase
   for every link/label; EB Garamond if any body copy is needed. Base 18px.
3. **Structure**: a single ruled vertical stack — eyebrow (`LONDON TECH WEEK ’26` in
   `.62rem` mono, `.2em` tracking, `#888`), big light serif name, one italic serif line,
   then social links as **full-width ruled rows** (border-top per row, like `.stack-cat` /
   `.modal-row`): mono label left, arrow/handle right, border brightens on tap.
4. **CTA**: keep the terminal motif — a copyable `$ npx neat.is` pill grounds it in brand.
5. **Motion**: only the `livePulse` dot (e.g. next to "at LTW now") and `.18s` border
   transitions. Nothing else.
6. **Spacing**: `--page-pad: 1.6rem`, generous vertical rhythm, tap targets ≥ 44px tall
   (the ruled-row pattern gives this for free).
7. **Avoid**: rounded cards, shadows, gradients-as-decoration, color icons — flatten any
   social icons to white line-art or just use mono text labels.

### Source artifacts
- HTML snapshot: `/tmp/neat-study/index.html`
- CSS snapshot: `/tmp/neat-study/main.css` (`/_astro/_slug_.Kr0yJAQm.css`)
- Fonts: Google Fonts — Cormorant Garamond, EB Garamond, DM Mono
