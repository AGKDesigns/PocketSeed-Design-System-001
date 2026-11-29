# DESIGN.md, Agent guide

> Read this first if you're an AI agent or contributor about to build with the Claimlayer Design System. It's the rules and the patterns that aren't obvious from the CSS.
>
> For **copy** (UI text, marketing, decks, anything a person reads), read [`VOICE.md`](VOICE.md): voice, vocabulary and the words we don't use.

The visual language is in `css/`. Every component is a class prefixed `.ps-`; every decision is a custom property prefixed `--ps-` (the prefix is kept from v1, when the system was "PocketSeed"). **Don't reach for raw colours, sizes or fonts: use a token or a class.**

---

## 0 · Philosophy

Claimlayer runs across an organisation, linking every claim a brand makes to the products, evidence and people behind it. The system has to make that feel **calm and precise**: an instrument, not a campaign.

- **Quiet by default, colour for meaning.** Near-black ink on a cool off-white. Colour appears when it says something: an outcome (Supported, Over-claim, Needs evidence, Inconclusive), a link, a risk. Decoration in colour dilutes the colours that matter.
- **The brand's words are the protagonist.** When we quote what a brand says, it's set in Newsreader, the only serif in the system. Everything that is ours (headings, labels, interface) stays sans and mono. A reader can always tell the brand's words from ours.
- **Show the reasoning.** Every outcome comes with its reason; every claim shows the evidence it stands on. Layouts lay claims next to their sources, not behind clicks.
- **Layers, not diagrams.** The mark is three stacked layers. Pages show relationships by stacking and overlapping (a claim card laid over a product photo, a layer stack of sources → evidence → product → claim) rather than with arrows.
- **Fits beside other brands.** The public profile and the embeds live on brands' own sites. They must sit there without fighting the host: white cards, no outlines on rows, small type, one green tag.
- **Strong because it's plain.** Big tight headings, generous space, hairline rules. If a choice feels expressive or "branded", it probably isn't Claimlayer.

---

## 1 · Colour rules (most important)

1. **Ink and paper do almost everything.** `--ps-ink` text on `--ps-paper` pages and `--ps-card` cards. `--ps-ink-soft` for leads and secondary text, `--ps-muted` for meta.
2. **Outcomes own their colours.** Green, amber, red and slate mean Supported, Over-claim, Needs evidence and Inconclusive. Don't use them for anything else: no green "Success!" banner that isn't about evidence, no red decoration. Use the outcome token families (`--ps-ok-*`, `--ps-over-*`, `--ps-need-*`, `--ps-inc-*`), never the raw brand hues.
3. **Links are blue** (`--ps-link`), underlined in running text. Focus rings are blue.
4. **Primary actions are ink**, not green. On claimlayer.io a primary CTA turns seed green on hover; on a dark section it's white and turns teal-bright.
5. **The accent is a light touch.** `--ps-accent` (green on light, teal on dark, auto-switching) is for the odd icon, a dot, a stat. Eyebrows are ink, not accent.
6. **One warm band per page.** `--ps-warm` cream is a pause in a long page (claimlayer.io's "One layer across the whole organisation"). Never the page background.
7. **Dark sections carry weight.** `.ps-bg-ink`: near-black with a faint teal glow, white headings, `#a7b2c3` body. Outcome tags and risk flags switch to their `-ink` versions automatically inside it.

| Surface | Class | Background |
|---|---|---|
| Page | `.ps-bg-paper` | `#f7f8fa` |
| Card | `.ps-bg-card` / `.ps-card` | `#ffffff` |
| Quiet fill | `.ps-bg-tint` | `#eef1f5` |
| Warm band | `.ps-bg-warm` | `#f5f3ee`, edged `#e8e4da` |
| Dark section | `.ps-bg-ink` | `#0a0f17` + teal glow |

**Contrast:** text keeps 4.5:1. `--ps-muted` passes on paper and white only; on tinted fills use `--ps-muted-strong` (the tint, warm and profile scopes switch automatically). Outcome words use the `-text` colours, not `-fg`. `--ps-faint` is never for text someone has to read.

Inside a white card, use the cool mid-greys for table heads, hover and selected rows (`--ps-mute-bg`, `--ps-mute-bg-2`, `--ps-mute-line`).

---

## 2 · Type rules

Four faces, one job each. Don't add a fifth.

| Face | Token | Job |
|---|---|---|
| Funnel Display 600 | `--ps-font-heading` | Page headings, display, headline numbers. Tight tracking |
| Newsreader | `--ps-font-claim` | A claim's own wording. Upright. Nothing else |
| Inter | `--ps-font-sans` | All interface text, body, card titles |
| JetBrains Mono | `--ps-font-mono` | Labels: eyebrows, outcome tags, risk flags, dates, IDs, column heads |

- **Headings:** `.ps-web-display` (fluid 46 → 104), `.ps-web-title` (fluid 34 → 54), `.ps-web-section` (36); slide scale `.ps-h-*`. Card and section titles inside a page stay Inter semibold, not Funnel.
- **Eyebrow:** `.ps-eyebrow` is mono uppercase, tracked, ink-soft, led by a three-bar glyph (the layers of the mark). `.ps-eyebrow-plain` drops the glyph inside cards.
- **Claim wording:** `.ps-claim`. If a heading quotes a claim, it's a claim, not a heading: Newsreader.
- **Highlighter:** `.ps-hl` puts a low green band behind a word (claimlayer.io's "**claim** your brand makes"). One per headline, at most. `.ps-hl-over` / `-need` / `-inc` mark a word in an outcome colour when annotating a claim.
- **Japanese:** Funnel Display and Newsreader have no CJK; it falls through to Noto Sans JP / Noto Serif JP, and heading tracking resets to 0 under `:lang(ja)`.
- **Retired:** Playfair Display and the "serif italic accent word" habit from v1. `.ps-serif` still works (it's Newsreader italic now) so old decks render; don't use it in new work.

---

## 3 · Two scales: slide vs web

- **Web scale (default):** everyday screens, 16px base.
- **Slide scale:** activates inside `.ps-slide` or `.ps-stage` (1920×1080). Bullets, feature cards, pills, list items, eyebrows and outcome tags grow automatically.

Building a slide? Wrap it in `.ps-slide`. Building a page? Don't.

---

## 4 · Buttons

| Class | Use | Look |
|---|---|---|
| `.ps-btn` | App UI: forms, dialogs, toolbars, menus | 14px, 8×14 padding, 6px corners |
| `.ps-btn` + `.ps-btn-cta` | Marketing CTAs | 50px tall, 15.5px semibold, 5px corners, ink with a soft drop shadow, seed-green hover, arrow nudges right |
| `.ps-btn` + `.ps-btn-lg` | Hero CTA | 58px tall, 17px |

Variants: `.ps-btn-primary` (ink), `.ps-btn-ghost` (quiet; as a CTA it's text only, for "See how a claim is built"), `.ps-btn-danger` (red, only for destroying something), `.ps-btn-accent`. Sizers: `.ps-btn-sm`, `.ps-btn-icon`.

On a dark section, the primary CTA is white. **No pill CTAs** (that was v1).

---

## 5 · Outcomes and risk

A claim is read in parts; each part gets one outcome, and the reason is always written down.

| Outcome | Class | Means |
|---|---|---|
| Supported | `.ps-outcome-ok` | The evidence backs the words |
| Over-claim | `.ps-outcome-over` | The words go further than the evidence |
| Needs evidence | `.ps-outcome-need` | Nothing on file backs this part yet |
| Inconclusive | `.ps-outcome-inc` | There's evidence, but it doesn't settle it |
| Not checked | `.ps-outcome-none` | Not read yet |

```html
<span class="ps-outcome ps-outcome-over"><span class="ps-dot-mini"></span>Over-claim</span>
<span class="ps-risk">Misleading</span>
```

- The tag always carries the **word**; colour repeats it, never replaces it (colour-blind readers, print, screen readers).
- **Risk flags** (`.ps-risk`: Misleading, Legal risk) are outlined, never filled, and sit **beside** an outcome, never instead of one.
- A block about one outcome can sit on its pale panel (`.ps-outcome-panel.ps-outcome-need`).
- **Publicly there's one tag:** "Evidence on file" (`.ps-evidence-tag`). The public never sees outcomes or risk flags.

---

## 6 · Icons (Lucide)

[Lucide](https://lucide.dev), pinned (`lucide@0.460.0` on the CDN; `lucide-react` in the app). `.ps-icon`: 16px default (`-sm` 14, `-lg` 20, `-xl` 28), stroke 1.75, the colour of the text around it (add `.ps-text-link` or `.ps-text-accent` to colour one).

```html
<script src="https://unpkg.com/lucide@0.460.0/dist/umd/lucide.min.js"></script>
<script>lucide.createIcons();</script>
```

Use them where a glance helps: evidence source icons (factory, flask, badge-check, users), team icons, buttons (trailing arrow on a CTA), tab strips. Not in prose, not on every bullet, not as decoration. Evidence rows put the icon in a round blue outline (`.ps-evidence-icon`).

---

## 7 · Component vocabulary

When you need a… | …use this
---|---
Surface | `.ps-bg-paper` / `.ps-bg-card` / `.ps-bg-tint` / `.ps-bg-warm` / `.ps-bg-ink`
Card | `.ps-card` (+ `-bare` / `-tight` / `-float` / `-ink`)
Claim, quoted | `.ps-claim-card` (+ `-text` / `-meta` / `-foot`), or `.ps-claim` on any element
Outcome | `.ps-outcome` + `-ok` / `-over` / `-need` / `-inc` / `-none`; `.ps-outcome-panel`
Risk | `.ps-risk`
Evidence | `.ps-evidence-list` + `.ps-evidence-row` (`.ps-evidence-icon`, `-title`, `-sub`, `-date`)
Outcome explainer | `.ps-legend` + `.ps-legend-item`
Logo | `.ps-lockup` (`assets/claimlayer-fullmark.svg` + `.ps-lockup-by` "by PocketSeed"); `.ps-mark` for the mark alone
Tag / chip | `.ps-pill` (+ `-solid` / `-accent` / `-sm` / `-xs`)
Label | `.ps-eyebrow`, `.ps-label-mono`
Highlight | `.ps-hl` (+ `-over` / `-need` / `-inc`)
Quiet list | `.ps-bullets`; `.ps-list-item` + `.ps-list-icon` / `-title` / `-sub`
Stat | `.ps-stat` + `-label` / `-value`
Page section | `.ps-section` / `.ps-section-tight` + `.ps-container`
Browser mockup | `.ps-browser` + `.ps-browser-bar` + `.ps-url`
Slide | `.ps-slide` inside `.ps-stage`; `.ps-chrome` header
Imagery | `.ps-image-frame` (+ `-square` / `-wide` / `-pano`), `.ps-image-grid`, `.ps-image-stack` + `.ps-image-overlay`, `.ps-pin`
Icon | `<i class="ps-icon" data-lucide="…">`

**App UI** (`webapp.css`): `.ps-field` / `.ps-label` / `.ps-input` / `.ps-textarea` / `.ps-select` / `.ps-helper`, `.ps-checkbox` / `.ps-radio` / `.ps-switch`, `details.ps-dropdown` + `.ps-menu`, `.ps-alert` (+ `-info` / `-success` / `-warn` / `-error`), `.ps-modal-*`, `.ps-avatar`, `.ps-tabs` + `.ps-tab`, `.ps-table`, `.ps-auth-shell`.

**Scopes:** `.ps-site` (claimlayer.io's tighter corners), `.ps-profile` (a brand's public profile: `.ps-profile-card`, `-rail`, `-row`, `.ps-evidence-tag`, `.ps-powered`).

**shadcn/ui projects** use `css/shadcn-bridge.css` instead of these classes.

**Don't recreate any of these.** If you're styling a `<button>` or a status tag from raw CSS, stop and use the class.

---

## 8 · Layout

`.ps-grid-2/3/4/5`, `.ps-flex`, `.ps-flex-col`, `.ps-items-*`, `.ps-justify-*`, `.ps-flex-wrap`, `.ps-flex-1`, `.ps-gap-{8…64}`, `.ps-container` (max 1136 + 24 gutter), `.ps-section` (128px, 64 on phones).

Marketing pages alternate: paper → warm band → paper → dark → paper → dark close. App pages: off-white rail, paper content, white cards.

---

## 9 · Adding to a project

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/AGKDesigns/PocketSeed-Design-System-001@v2/css/claimlayer.css">
```

Tailwind + shadcn: `tokens.css` then `shadcn-bridge.css` after `@import "tailwindcss"`. Classes are the contract; don't wrap them in framework components unless it's for ergonomics.

Reference site: <https://pocketseed-design-system.pages.dev>.

---

## 10 · Common mistakes

1. **Hardcoding hex.** Use the token. Outcome colours especially: `var(--ps-over-fg)`, not `#a96200`.
2. **Colour without the word.** An outcome shown by colour alone. Always the label.
3. **Using an outcome colour for decoration.** Green buttons, red headings, amber borders.
4. **Funnel Display for a claim, or Newsreader for our heading.** Claim wording is Newsreader; our headings are Funnel.
5. **Pill CTAs, 20px card corners, warm cream pages, Playfair italics.** v1 habits.
6. **Green eyebrows.** Eyebrows are ink mono with the glyph.
7. **`.ps-btn-cta` inside the app.** Too big for forms and dialogs; use `.ps-btn`.
8. **Mixing slide and web ramps.**
9. **Outlines on public profile rows.** Rows are tinted, not boxed.
10. **Showing outcomes or risk flags publicly.** The public sees "Evidence on file" only.
11. **More than one highlight per headline, or highlight + bold + colour on one word.** Pick one.
12. **`<br>` in headlines.** They balance themselves (`text-wrap: balance`).
13. **The PocketSeed logo on Claimlayer surfaces.** Use the Claimlayer lockup; "by PocketSeed" is text beside it.

---

## 11 · Recipes

### Hero (claimlayer.io)
```html
<section class="ps-site ps-section">
  <div class="ps-container">
    <span class="ps-eyebrow">Infrastructure for claims compliance</span>
    <h1 class="ps-web-display">Stay on top of every <span class="ps-hl">claim</span> your brand makes.</h1>
    <p class="ps-web-lead">Claimlayer runs across your organisation, linking every claim to the products, evidence and people behind it.</p>
    <div class="ps-flex ps-items-center ps-gap-16">
      <a class="ps-btn ps-btn-cta ps-btn-primary" href="#">Try it on one product <i class="ps-icon" data-lucide="arrow-right"></i></a>
      <a class="ps-btn ps-btn-cta ps-btn-ghost" href="#">See how a claim is built</a>
    </div>
  </div>
</section>
```

### Claim with its evidence
```html
<article class="ps-claim-card">
  <span class="ps-eyebrow ps-eyebrow-plain">Corrowen · Field Jacket</span>
  <p class="ps-claim ps-claim-card-text">Shell made from 100% recycled polyester.</p>
  <div class="ps-claim-card-meta">
    <span class="ps-outcome ps-outcome-over"><span class="ps-dot-mini"></span>Over-claim</span>
    <span class="ps-risk">Misleading</span>
    The GRS certificate covers 64%.
  </div>
</article>
<div class="ps-evidence-list">
  <div class="ps-evidence-row">
    <span class="ps-evidence-icon"><i class="ps-icon" data-lucide="flask-conical"></i></span>
    <div><div class="ps-evidence-title">Independent lab</div><div class="ps-evidence-sub">PCR content test</div></div>
    <span class="ps-evidence-date">Mar 2026</span>
  </div>
</div>
```

### Dark closing section
```html
<section class="ps-section ps-bg-ink">
  <div class="ps-container">
    <h2 class="ps-web-display">Try it on one real product.</h2>
    <p class="ps-web-lead">Send us one product and the files behind it.</p>
    <a class="ps-btn ps-btn-cta ps-btn-primary" href="#">Try it on one product</a>
  </div>
</section>
```

### Light content slide
```html
<div class="ps-slide ps-bg-paper ps-relative">
  <header class="ps-chrome">
    <img class="ps-chrome-logo" src="assets/claimlayer-fullmark.svg" alt="Claimlayer" />
    <div class="ps-chrome-meta"><span>Section</span><span class="ps-mono">04 / 15</span></div>
  </header>
  <span class="ps-eyebrow">Four outcomes</span>
  <h2 class="ps-h-title">Every claim, read in parts.</h2>
  <p class="ps-lead">Each part gets one outcome, and the reason is written down.</p>
</div>
```

### Public profile
```html
<div class="ps-profile">
  <div class="ps-profile-card">
    <nav class="ps-profile-rail"><a aria-current="page">Overview</a><a>Products</a><a>Claims</a><a>How this works</a></nav>
    <main>
      <div class="ps-profile-row">
        <p class="ps-claim">Our bottle is made from 100% recycled glass.</p>
        <span class="ps-evidence-tag">Evidence on file</span>
      </div>
    </main>
  </div>
</div>
```

---

## 12 · When the system doesn't have it

1. Check `specimens/` first.
2. One-off: inline style, using tokens.
3. It repeats: extend the system. Add a token to `tokens.css`, a class to the right file, a specimen entry, and a line here and in the README.
4. **Don't fork tokens.** `--my-app-green` defeats the system.
