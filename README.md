# Claimlayer Design System

*by PocketSeed* · v2

The visual language of **Claimlayer**: the app, a brand's public profile, the embeds a brand puts on its own site, claimlayer.io, and our decks. It's packaged so any project can pick it up in one line.

**In one paragraph.** Calm, precise, quiet. Near-black ink on a cool off-white, one warm cream band where a page needs a pause, a dark section where it needs weight. Headings in Funnel Display, set tight. A brand's own words, whenever we quote them, in Newsreader. Labels in mono uppercase. Colour is kept for meaning: four claim outcomes, links in blue. Claimlayer sits beside other brands' pages and products, so it never competes with them. See [`DESIGN.md`](DESIGN.md) for the rules.

> **AI agents:** read [`DESIGN.md`](DESIGN.md) (visual rules) and [`VOICE.md`](VOICE.md) (voice, vocabulary, copy rules) before writing code or copy with this system.

## Pull it into a project

Plain CSS and assets. No build, no install.

### One-line CDN (recommended)

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/AGKDesigns/PocketSeed-Design-System-001@v2/css/claimlayer.css">
```

Pin a major version (`@v2`). `@v1` still serves the old PocketSeed look, unchanged, for anything that hasn't moved. `@main` follows the latest and will move under you.

### Copy into the project

Drop `css/` and `assets/` next to your static files and link `css/claimlayer.css`.

### Tailwind v4 + shadcn/ui

Import the tokens and the bridge after Tailwind. Every shadcn component picks up the skin, and the tokens become utilities (`bg-status-success-tag`, `font-heading`, `font-claim`, `text-link`).

```css
@import "tailwindcss";
@import "./claimlayer/css/tokens.css";
@import "./claimlayer/css/shadcn-bridge.css";
```

The Claimlayer app works this way (its copy lives in the PocketSeed monorepo at `apps/web/src/styles/`). A product that must not call Google before consent self-hosts the four font families instead of using `base.css`'s Google Fonts import.

### Then use the classes

Everything is namespaced `.ps-` (kept from v1 so nothing breaks), so it never collides with the host page:

```html
<section class="ps-section ps-bg-paper">
  <div class="ps-container">
    <span class="ps-eyebrow">Claim readiness</span>
    <h2 class="ps-web-title">Four outcomes, always with the reason.</h2>
    <article class="ps-claim-card">
      <p class="ps-claim ps-claim-card-text">Our bottle is made from 100% recycled glass.</p>
      <div class="ps-claim-card-meta">
        <span class="ps-outcome ps-outcome-ok"><span class="ps-dot-mini"></span>Supported</span>
        4 sources
      </div>
    </article>
  </div>
</section>
```

## Browse the system

The reference site is hosted at **<https://pocketseed-design-system.pages.dev>**. Cloudflare Pages deploys it on every push to `main`, and every branch gets a preview. Colours, type, components, the app, the public profile, the marketing page, slides. Agents can fetch any page directly.

## What's in the box

```
├── README.md                ← this file · adoption + reference
├── DESIGN.md                ← agent guide · rules, recipes, mistakes
├── VOICE.md                 ← voice, vocabulary, copy rules
├── philosophy.html          ← the design rules as a page
├── voice.html               ← the voice guide as a page
├── index.html               ← the spec site's landing page
├── _headers                 ← Cloudflare Pages cache + security headers
├── css/
│   ├── claimlayer.css       ← all-in-one entry (use this)
│   ├── pocketseed.css       ← v1 entry name, imports claimlayer.css
│   ├── tokens.css           ← design tokens (CSS variables)
│   ├── base.css             ← fonts, resets, element defaults, links, focus
│   ├── type.css             ← type ramps (slide + web), eyebrow, claim, highlight
│   ├── components.css       ← surfaces, cards, pills, buttons, slides, imagery
│   ├── webapp.css           ← forms, menus, alerts, modals, avatars, tabs, tables
│   ├── claims.css           ← outcome tags, risk flags, claim card, evidence rows,
│   │                           legend, lockup, .ps-site and .ps-profile scopes
│   └── shadcn-bridge.css    ← Tailwind v4 + shadcn/ui bridge (not in the entry)
├── assets/
│   ├── claimlayer-fullmark.svg        ← mark + wordmark · light surfaces
│   ├── claimlayer-fullmark-white.svg  ← mark + wordmark · dark surfaces
│   ├── claimlayer-mark.svg / -white   ← mark alone · favicons, tight spaces
│   ├── claimlayer-wordmark.svg        ← wordmark alone
│   ├── claimlayer-favicon.svg
│   └── pocketseed-*.png               ← v1 logos, kept for old decks
└── specimens/
    ├── colors.html          ← neutrals, brand, outcomes, risk
    ├── typography.html      ← four faces, both ramps, labels, claim, highlight
    ├── components.html      ← every component, in isolation
    ├── forms.html           ← inputs, dropdowns, alerts, modal, tabs
    ├── patterns.html        ← composed slide archetypes
    ├── imagery.html         ← image frames, grids, overlays, composition
    ├── icons.html           ← Lucide + conventions
    ├── language.html        ← Japanese and other scripts
    ├── slide-template.html  ← starting points for decks
    ├── web-page.html        ← a claimlayer.io-style marketing page
    ├── web-app.html         ← the Claimlayer app: rail, claims list
    ├── public-profile.html  ← a brand's public profile, hosted and as a modal
    ├── web-app-credential.html ← the public Product Passport page (v1 filename kept)
    └── web-app-widget.html  ← the embed a brand puts on its own site
```

## Tokens (the source of truth)

Every decision is a custom property in `css/tokens.css`. Change the token, the system follows.

### Neutrals

| Token | Hex | Use |
|---|---|---|
| `--ps-ink` | `#0b1220` | Headings, body, primary buttons |
| `--ps-ink-soft` | `#364152` | Secondary text, leads |
| `--ps-muted` | `#677386` | Captions, meta (on paper and white) |
| `--ps-muted-strong` | `#5f6b7d` | Muted text on tinted fills; `.ps-bg-tint`, `.ps-bg-warm` and `.ps-profile` switch to it |
| `--ps-faint` | `#98a2b3` | Disabled and decorative only, never text that must be read |
| `--ps-line` / `--ps-line-soft` | `#e1e5eb` / `#eceff3` | Borders / dividers inside cards |
| `--ps-paper` | `#f7f8fa` | The page |
| `--ps-paper-warm` | `#eef1f5` | Chips, hover, quiet fills (v1: a cream; the name stayed) |
| `--ps-card` | `#ffffff` | Cards |
| `--ps-sidebar` | `#f8f8f6` | The app's side rail |
| `--ps-warm` / `--ps-warm-line` | `#f5f3ee` / `#e8e4da` | The warm cream band, one per page at most |
| `--ps-bg-page` / `--ps-ink-panel` | `#0a0f17` / `#101826` | Dark section / a panel on it |

### Brand

| Token | Hex | Use |
|---|---|---|
| `--ps-blue` (`--ps-link`) | `#1f6f96` | Links, focus rings, the evidence layer |
| `--ps-seed` | `#17805c` | Hover on primary CTAs and quiet links |
| `--ps-green-deep` | `#1d8656` | "Supported"; the accent on light surfaces |
| `--ps-teal` / `--ps-teal-bright` | `#2dadc7` / `#3fc4b6` | Accents and hover on dark |
| `--ps-red` / `--ps-amber` / `--ps-slate` | `#bf3627` / `#a96200` / `#536074` | Outcome hues, destructive actions |
| `--ps-green` / `--ps-leaf` / `--ps-purple` | `#4caf50` / `#7ed957` / `#6a4ed8` | Vivid dots, charts, the live map |

### Claim outcomes

Four outcomes (plus Not checked), each a family: `-fg` the hue (dots, icons, large text), `-text` small text on its tag or panel, `-tag` tag fill, `-bg` pale panel, `-mark` highlight. Dark-surface versions end `-ink`. Every `-text` on its `-tag` is at least 4.5:1.

| Outcome | fg | text | tag | panel |
|---|---|---|---|---|
| Supported (`ok`) | `#1d8656` | `#1d6b45` | `#dff3e8` | `#f0f9f4` |
| Over-claim (`over`) | `#a96200` | `#7a4d00` | `#fdeccb` | `#fff8ec` |
| Needs evidence (`need`) | `#bf3627` | `#9e2c20` | `#fbe2de` | `#fdf2f0` |
| Inconclusive (`inc`) | `#536074` | `#536074` | `#e6eaf0` | `#f3f5f8` |
| Not checked (`none`) | `#677386` | `#5f6b7d` | `#eef1f5` | — |

Risk flags (Misleading, Legal risk) are outlined in `--ps-risk-fg` `#b23b31`, never filled.

### Type

| Face | Job |
|---|---|
| **Funnel Display** 600 | Page headings and headline numbers, tracked tight (`-0.042em` display, `-0.03em` headings) |
| **Newsreader** | A claim's own wording, wherever it's quoted. Never our own headings |
| **Inter** | Everything else in the interface |
| **JetBrains Mono** | Labels: eyebrows, outcome tags, dates, IDs. Uppercase, tracked `0.1em` |

Playfair Display is retired. `.ps-serif` and `--ps-font-serif` now point at Newsreader so old decks still render.

Two ramps: `.ps-h-*` for the 1920×1080 slide stage, `.ps-web-*` for screens (`.ps-web-display` is fluid, 46 → 104px, as on claimlayer.io).

### Corners and spacing

App: `--ps-radius-sm` 6 (chips, buttons), `--ps-radius-md` 10 (cards), `--ps-radius-xs` 3 (tags, flags). claimlayer.io runs tighter: wrap a marketing page in `.ps-site` (3 / 4 / 6 / 8). Spacing runs `--ps-space-2` to `--ps-space-128`; sections on claimlayer.io are 128px (64 on phones).

## Components

Every class, by file, with its purpose: [`DESIGN.md` § 7](DESIGN.md#7--component-vocabulary). Seen in isolation: `specimens/components.html` and `specimens/forms.html`.

New in v2 (`claims.css`): `.ps-outcome` (+ `-ok` / `-over` / `-need` / `-inc` / `-none`), `.ps-outcome-panel`, `.ps-risk`, `.ps-claim-card`, `.ps-evidence-row`, `.ps-legend`, `.ps-lockup`, `.ps-section` / `.ps-container`, `.ps-site`, `.ps-profile` (+ `.ps-profile-card` / `-rail` / `-row`), `.ps-evidence-tag`, `.ps-powered`. In `type.css`: `.ps-claim`, `.ps-hl`, `.ps-label-mono`, `.ps-font-heading`.

### Icons

[Lucide](https://lucide.dev), pinned:

```html
<script src="https://unpkg.com/lucide@0.460.0/dist/umd/lucide.min.js"></script>
<script>lucide.createIcons();</script>
```

16px by default, stroke 1.75, used sparingly. The app uses `lucide-react`.

## Building something new

- **A deck:** copy a `.ps-slide` block from `specimens/slide-template.html`.
- **A marketing page:** start from `specimens/web-page.html` (wrapped in `.ps-site`).
- **App UI:** `specimens/web-app.html` and `specimens/forms.html`; in a shadcn project use the bridge.
- **Anything public about a brand:** `specimens/public-profile.html` and `web-app-credential.html` (the Product Passport page).

If a project has its own components, import `tokens.css` alone. **The tokens are the contract; the components are conveniences.**

## Versioning

Lightweight semver via git tags; jsDelivr serves each tag. `v2.0.0` is the Claimlayer look. Every v1 class and token name still exists, so moving a project from `@v1` to `@v2` changes how it looks, not whether it works. What changed visually: the palette (warm cream → cool off-white), headings (Inter → Funnel Display), the serif (Playfair → Newsreader), CTAs (pill → 5px), card corners (20 → 10), eyebrows (green → ink mono with the layers glyph).

```bash
git tag v2.0.0 && git push --tags   # jsDelivr sees it within minutes
```

## Deploying the spec site

Cloudflare Pages deploys `main` (project `pocketseed-design-system`). One-off deploy from a checkout:

```bash
wrangler pages deploy . --project-name=pocketseed-design-system
```

No build step. `_headers` sets cache and security headers.

## Credits

Claimlayer by PocketSeed. v1 (PocketSeed) May 2026 · v2 (Claimlayer) November 2026.
