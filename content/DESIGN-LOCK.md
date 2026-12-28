# Littoralicious — DESIGN LOCK (component contracts)

> **LOCKED 2026-06-25.** The sealed design system lives in `assets/css/style.css`. These are the canonical
> components and their **exact markup** — verbatim from the live stylesheet (littoralicious.com). **Use these
> classes; never hand-roll an inline card or invent CSS.** Pairs with `DNA.md` → *Captivating design*. To use:
> build the BODY only from the blocks below; head/masthead/footer are generated at publish.
>
> **2026-12-28 — the notebook set.** The rebuilt templates add one signature device each, as NEW classes
> in a second stylesheet, `assets/css/notebook.css`. `style.css` stays sealed and unchanged. Contracts:
> *The notebook set*, below.

## Tokens (do not change)
- Paper `#fafafa` · ink `#0a0a0a` · sea `#2d4a5e` · salt `#94a3b8`. Identity-card navy `#1a2a3a` + gold `#c4a35a`.
- Georgia serif headlines · system sans body · SF Mono (`--font-mono`) for data/labels. Perfect-Fourth scale (1.333).
- No gradients, no rounded corners on content blocks, no stock photography, monochrome images. Metric units (°F in parens).

---

## The locked component library

### Opening promise — `summary-box` (RETIRED 2026-08-26 — replaced by the sum-up below; CSS kept for older pages)
```html
<div class="summary-box"><strong>What you'll get</strong><ul><li>…</li></ul></div>
```


### Sum-up — `article-toc` + `article-toc__desc` (the opener on pages built before 2026-12-28; a rebuilt template carries none)
```html
<div class="article-toc"><p class="article-toc__title">In this piece</p><ol>
  <li><a href="#science">The Science</a><span class="article-toc__desc">one line on what the section holds</span></li>
</ol></div>
```
Sits after the intro, before the first section. Every section listed, every line a real description, every title a working anchor.

### Click-to-define — `term[data-def]` → `term-pop` (added 2026-08-26)
```html
<span class="term" data-def="One or two lines that capture exactly the sense of the word.">word</span>
<span class="term" data-kind="story" data-word="Daphne" data-def="The tale, told in three or four lines.">Daphne</span>
```
JS in `main.js` builds the popover (`.term-pop`, `--story` variant); keyboard-reachable; one open at a time. Plain text only in `data-def`.

### Pairing cards — `pair-cards` > `details.pair-card` (added 2026-08-26)
```html
<div class="pair-cards">
  <details class="pair-card"><summary><span class="pair-card__name">Bay + dried beans</span><span class="pair-card__region">Türkiye · Greece</span></summary><div class="pair-card__body"><p>why it works</p></div></details>
  <details class="pair-card pair-card--wild">…</details>   <!-- the littoral wild card, starred -->
</div>
```
The card shows the pairing only; the reason opens on click and the open card spans the row.

**Also the options card set** — varieties (01), alternatives (the-locker), added 2026-08-26: the same component, three beats in the body —
`<strong>Flavour profile:</strong>`, `<strong>Best for:</strong>`, then one or two sentences of story told
nowhere else in the piece. The `pair-card__reg` chip says what the thing IS, not a pairing register.

### Fold — `details.fold` (added 2026-08-26; the intro's read-more)
```html
<details class="fold"><summary>Read more — where it comes from</summary><div class="fold__body"><p>…</p></div></details>
```

**The specimen case** — `fold--specimen` (added 2026-09-01; template 01's intro): the same glass with the sketch ON the pane, a herbarium sheet under its glass. Label = the Latin name (italic) + a one-line hint; the drawing sits at the right with its buyer's caption; the body carries the name and the origin around one `note--key`. It is the first thing on the page — no scene line above it (founder rule 2026-09-01) — and the taste follows it; the sum-up never goes inside.
```html
<details class="fold fold--specimen"><summary><span><span class="fold__title">Genus species</span><span class="fold__hint">…</span></span><span class="fold__art"><svg …></svg><span class="fold__caption">…</span></span><span class="fold__chev"></span></summary><div class="fold__body"><p>…</p><p>…</p><div class="note note--key"><p>…</p></div><p>…</p></div></details>
```


### Galley tiles — `tiles` > `tile` (added 2026-08-26; Galley Intel's field)
```html
<div class="tiles">
  <div class="tile tile--wide" style="--t:#2d4a5e"><span class="tile__name">Laurel butter</span><span class="tile__how">method, temperature, why</span></div>
  <div class="tile" style="--t:#6f8a6a"><span class="tile__name">Bay oil</span><span class="tile__how">one line</span></div>
</div>
```
Hue per tile via the inline `--t` custom property (the second lock-safe inline, with Trade Winds' `--tw-accent`). `tile--wide` spans two columns.

### Specimen sketch — `figure.specimen` (added 2026-08-26)
Floats right at ≥720px (252px) so the prose runs around it; centres at a 240px cap below. Inline hatched SVG, pure `#0a0a0a`, transparent ground. Generator: `_pencil-art/galley-sketches/sketch.py`.

### Pairing register chip — `pair-card__reg` (added 2026-08-26)
`Traditional` · `Modern` · `Compound` · `From the littoral`, inside the card's `<summary>` above the name.

### Lab link — `[data-open-lab]` (added 2026-08-26)
```html
<a href="#pairings" data-open-lab>Pairing Wheel</a>
```
Opens the Spoon Lab panel instead of navigating — the way an article points at a tool that has no page yet.
Handled in `assets/js/tools-widget.js`; the `href` is the no-JS fallback, so make it a same-page anchor and
the reader stays where they are. Say the tool is **simmering**; never promise a date.

### Say to your sous chef — `sous` (added 2026-09-05; Technique, Study Decoded and Equipment Review only since 2026-09-08)
```html
<div class="sous"><p>Board goes back in the rack on its edge, never flat.</p></div>
```
**Only three templates carry it (founder ruling 2026-09-08): Technique (02), Study Decoded (04) and
Equipment Review (10).** Everywhere else the piece opens on its own register — the specimen case, the
dated scene, the headnote, the Signal Board, Since last week — and a line worth saying out loud is
written as plain prose, not put in this box. Do not reach for `.sous` outside those three.

On those three it is the first block on the page: one sentence a chef would say out loud to their
sous chef — the answer, imperative, specific, no hedge — with everything below it as the science
behind that sentence. The eyebrow is drawn by CSS; never type the label. **It replaced the closing
takeaway box, which stays retired on every template.**

### Source marker — `ref` (added 2026-09-05)
```html
<sup class="ref" data-kind="source" data-word="Salazar et al. 2020"
     data-def="Salazar, J.K. et al. PLOS ONE 15(6):e0235472, 2020. DOI 10.1371/journal.pone.0235472 — guacamole pH 4.82 against 6.82 for plain avocado."></sup>
```
A numbered superscript that opens its citation in the shared `.term-pop` popover (`main.js`). **The
element is empty** — the numeral is a CSS counter reset on `.article__content`, so re-ordering the
prose never renumbers anything by hand. `data-def` is plain text (no markup, no clickable DOI), which
is why the full copyable citation still lives in the folded Sources block. Prose carries no
parenthetical citations: the marker replaces them.

### Sources, folded — `fold--sources` (added 2026-09-05)
```html
<details class="fold fold--sources">
  <summary><span class="fold__title">Sources</span><span class="fold__chev"></span></summary>
  <div class="fold__body">
    <div class="article-sources"><strong>Sources</strong><p>…</p></div>
  </div>
</details>
```
The citation strip behind one click at the foot. **Keep the inner `<div class="article-sources">`
byte-identical and put no nested `<div>` inside it** — `tools/lint.mjs` exempts that block by matching
the opening tag and stopping at the first `</div>`; nesting breaks the exemption and citation text
starts tripping the banned-word and prose-density checks.

### Payslip — `payslip` (Career & Industry, added 2026-09-05)
```html
<div class="payslip" data-payslip>
  <div class="payslip__head"><span class="payslip__eyebrow">Payslip</span><span class="payslip__for" data-out="band">…</span></div>
  <div class="payslip__controls"><div class="payslip__ctl"><b>Vessel</b>
    <button class="payslip__opt" data-k="size" data-v="60" aria-pressed="true">40–60 m</button></div></div>
  <div class="payslip__lines">
    <div class="payslip__line"><span>Gross, a month<small>…</small></span><span class="payslip__fig" data-out="gross">…</span></div>
    <p class="payslip__group">Not on the slip</p>
  </div>
  <div class="payslip__total"><span>What you walk in and say</span><span class="payslip__fig" data-out="gross">…</span></div>
  <div class="payslip__foot">…<a href="/pay-check/" data-open-lab>Pay Check tool</a>…</div>
</div>
```
Driven by `assets/js/payslip.js` (loaded per-article, like `recipe.js` — not injected). **Ship it with a
real band already written into the markup** so it reads as a filled payslip with JavaScript off.
**Honesty contract, and it is the point of the card:** every figure stays a RANGE because the guides
disagree; tax and social contributions are not deducted at source on most yacht contracts and depend on
the reader's residency, so the card never invents a net figure — it names the line as *your figure* and
hands the arithmetic to the Pay Check tool. Tips never touch the hourly.

### PDF preview — `rcp-preview` (Recipe Blueprint, added 2026-09-05)
```html
<details class="rcp-fold">
  <summary>See the card first — one page, before you download it</summary>
  <div class="rcp-fold__body">
    <object class="rcp-preview" data="../print/<slug>-recipe-card.pdf" type="application/pdf">
      <p class="rcp-preview__fallback">…<a href="…" target="_blank" rel="noopener">Open in a new tab</a></p>
    </object>
    <p class="rcp-preview__fallback">Reading on a phone? <a href="…" target="_blank" rel="noopener">Open the card in a new tab</a>.</p>
  </div>
</details>
```
Answers "can they see the PDF before it downloads?" — yes. Inside a native `<details>`, so the file is
not fetched until asked for. Chrome, Firefox, Edge and desktop Safari render it inline; iOS Safari and
some Android browsers do not and fall through to the link, so **that link is never optional**.

### Callout notes — `note` + modifier (each auto-labels via ::before)
- `note--key` → **Key Point** · `note--science` → **The Science** · `note--action` → **Takeaway** ·
  `note--warning` → **Warning** · `note--quote` → pull-quote (no label).
```html
<div class="note note--science"><p>…the mechanism, where it bites…</p></div>
<div class="note note--quote"><p>One striking line.</p></div>
```
- **Custom-labelled box** (invent the label): `<div class="note" data-label="The Number"><p>…</p></div>`

### Inline emphasis
- `<mark>key phrase</mark>` · `<span class="highlight">…</span>` · `<span class="term">jargon</span>` (inline def) ·
  `<span class="highlight highlight--term">…</span>`.

### At-a-Glance stat grid — `glance` (light, mid-piece, scannable numbers)
```html
<div class="glance">
  <div class="glance__cell"><span class="glance__num">8</span><span class="glance__label">Pairings</span></div>
  <!-- repeat cells; mono numerals in sea-blue, auto-fit grid -->
</div>
```

### Identity Card — `id-card` (dark navy/gold vitals; `--origin` = tradition variant)
```html
<div class="id-card id-card--origin">
  <h3 class="id-card__title">The Keystone Pairing</h3>
  <div class="id-card__grid">
    <div><span class="id-card__label">The compound</span><span class="id-card__value">Curcumin</span></div>
    <!-- repeat label/value pairs -->
  </div>
</div>
```
*Use for: Shore Larder ingredient vitals, Port Call vitals, a hero fact-block. **`--origin` is retired from Heritage** (founder rule 2026-09-05) — those founding facts now ride the historical arrow. The variant survives for other uses and for older pages.*

### Labelled section rail — `divider`
```html
<div class="divider"><span class="divider__text">The anti-pairings</span></div>
```

### Citation card — `citation-card` (sourced claim, with grade chip)
```html
<div class="citation-card">
  <span class="citation-card__eyebrow">The foundational paper</span>
  Author A, Author B. "Title." <span class="citation-card__journal">Journal</span>, Year.
  <span class="citation-card__doi">doi:…</span>
  <span class="citation-card__grade">Grade A · absorption</span>
</div>
```

### Verdict chip — `verdict-chip` (Equipment Review signature: BUY / SKIP / BUY IF, pinned at the top of The Verdict; added 2026-08-24)
```html
<span class="verdict-chip verdict-chip--buy">Buy</span>   <!-- exactly one modifier: --buy / --skip / --buy-if -->
```

### Register Ladder — `register-ladder` (Ingredient Deep-Dive four-stop rail)
```html
<div class="register-ladder">
  <div class="register-ladder__stop register-ladder__stop--trad">Traditional<span>…</span></div>
  <div class="register-ladder__stop register-ladder__stop--modern">Modern<span>…</span></div>
  <div class="register-ladder__stop register-ladder__stop--frontier">Frontier<span>…</span></div>
  <div class="register-ladder__stop register-ladder__stop--poetic">Poetic<span>…</span></div>
</div>
```

### Historical arrow — `heritage-timeline` (Heritage signature; rebuilt from a flat ribbon into a chronological arrow 2026-09-05)
```html
<div class="heritage-timeline">
  <div class="heritage-timeline__stop">
    <span class="heritage-timeline__date">1789</span>
    <span class="heritage-timeline__label">what happened, in the reader's terms</span>
    <span class="heritage-timeline__fact">born: the coastline · of necessity: the hunger that made it</span>
  </div>
  <!-- 3–6 stops; the last is always the present, and the arrow points at it -->
</div>
```
A spine running left to right, a ruler tick rising at each dated stop, a taller tick and an arrowhead
at the present. The optional `__fact` line in italic carries the founding facts the **retired Origin
Card** used to hold (born / of necessity / the constraint / first hands / defended by) — the
`id-card--origin` variant is no longer used on Heritage (founder rule 2026-09-05). Markup contract is
unchanged from the ribbon, so existing pieces upgrade with no edit.
⚠ `overflow-x: auto` makes the block axis clip as well, so the container's `padding-top` is what keeps
the ticks and the arrowhead from being cut off. Do not remove it.

### Cook-This-Port — `cook-this-port` (Port Call action grid)
```html
<div class="cook-this-port">
  <div><span class="cook-this-port__label">Buy</span> …</div>
  <!-- repeat cells -->
</div>
```

### Data table — `data-table`
```html
<table class="data-table"><thead>…</thead><tbody>…</tbody></table>
```

### Galley plan — `galley-plan` (NEW — the Tight Ship signature: station-map wrapper around a `data-table`)
```html
<div class="galley-plan">
  <table class="data-table"><thead>…</thead><tbody><!-- stations / zones / roles --></tbody></table>
</div>
```
*Tight Ship only — the protocol laid out as parallel stations. Never wrap a non-operational table in it.*

### Section kicker — `p.kicker` (NEW — one-line value promise under an `<h2>`)
```html
<h2>The System</h2>
<p class="kicker">One-line value promise under the h2 — what this section buys the reader.</p>
```

### Science box — `science-box` (labelled evidence panel; alternative vessel to `note--science`)
```html
<div class="science-box">
  <div class="science-box__label">Evidence</div>
  <div class="science-box__title">The mechanism, named</div>
  <div class="science-box__content"><p>Two or three sentences, cause → effect.</p></div>
</div>
```

### Article TOC — `article-toc` (in-page contents, anchor links)
```html
<div class="article-toc">
  <p class="article-toc__title">In This Article</p>
  <ul><li><a href="#job">The Job It Has to Do</a></li><!-- repeat --></ul>
</div>
```

### Article sources — `article-sources` (closing source strip)
```html
<div class="article-sources">
  <p><strong>Sources</strong></p>
  <p>Named source 1 | Named source 2 | Named source 3</p>
</div>
```

### Signal Board — `signal-board` (Supply Alert & Forecast signature, the NOW half: present-tense number / direction / window, pinned under the lede)
```html
<div class="signal-board">
  <span class="board-eyebrow">Signal</span>
  <div class="signal-board__grid">
    <div><span class="signal-board__num">00%</span><span class="signal-board__label">the number that moved</span></div>
    <div><span class="signal-board__num">Rising</span><span class="signal-board__label">direction (rising / falling / holding)</span></div>
    <div><span class="signal-board__num">0&ndash;0 wks</span><span class="signal-board__label">window to act</span></div>
  </div>
</div>
```
*Three cells, no fourth — that is the silhouette. Pairs with the evidence ledger:*
```html
<ol class="signal-ledger">
  <li>What is moving, the figure, the named source. <span class="signal-ledger__points">&rarr; points to: how it nudges the call.</span></li>
</ol>
```

### Forecast scorecard — `forecast-scorecard` (Supply Alert & Forecast signature, the AHEAD half: the call + horizon + confidence, and the falsify line — the two boards are one template since 2026-09-01)
```html
<div class="forecast-scorecard">
  <span class="board-eyebrow">Forecast</span>
  <div class="forecast-scorecard__grid">
    <div><span class="forecast-scorecard__num">The call</span><span class="forecast-scorecard__label">direction + magnitude, one line</span></div>
    <div><span class="forecast-scorecard__num">20XX</span><span class="forecast-scorecard__label">horizon date</span></div>
    <div><span class="forecast-scorecard__num">Watching</span><span class="forecast-scorecard__label">confidence (likely / watching / firm)</span></div>
  </div>
  <p class="forecast-scorecard__falsify"><strong>Falsifies if:</strong> the one observable that kills this call.</p>
</div>
```

### Trade Winds rack — `tw-case-grid` / `tw-hub-grid` / `tw-band-ladder` (Trade Winds only; per-card accent = inline `--tw-accent` var, the one lock-safe inline)
```html
<div class="tw-case-grid">
  <div class="tw-case-grid__card" style="--tw-accent:#1a1a1a;"><strong>Case A</strong><p>…the test, the catch, what crew must do…</p></div>
</div>
<div class="tw-hub-grid">
  <div class="tw-hub-grid__hub" style="--tw-accent:var(--color-sea);"><strong>Hub One</strong><p>…named centres, known for, season…</p></div>
</div>
<div class="tw-band-ladder">
  <div class="tw-band-ladder__row"><div class="tw-band-ladder__amount"><span>Band</span><strong>$X&ndash;XK</strong></div><div class="tw-band-ladder__note">…what this band demands…</div></div>
  <div class="tw-band-ladder__row tw-band-ladder__row--top"><div class="tw-band-ladder__amount"><span>Top</span><strong>$X&ndash;XK+</strong></div><div class="tw-band-ladder__note">…the ceiling…</div></div>
</div>
```

### Recipe engine — `rcp-*` (The Blueprint's interactive recipe kit — one contract, copy from `templates/recipe-blueprint.html`)
The full class family: `rcp-story(__kicker)` origin beat · `rcp-stats` `<dl>` strip · `rcp-card(__btn)` PDF links (Metric + cups / lb-oz + cups) ·
`rcp-ratio(__body)` baker's-% `<details>` · `rcp-scaler` (`data-base-yield`/`data-yield-unit`) · `rcp-group` + `rcp-ings`/`rcp-ing(__q/__n/__note)`
checkbox list (`data-qty`/`data-unit`) · `rcp-progress` + `rcp-steps`/`rcp-step(__check/__body)` · `rcp-why(__body)` cited `<details>` ·
`rcp-fold(__body)` bottom folds · `rcp-meta` reset row. **Contract:** never re-order `.rcp-ing`/`.rcp-step` after publish (ticks persist by DOM
index); `rcp-why`/`rcp-ratio`/`rcp-fold` are native `<details>` — no JS; copy the markup from the template, never re-derive it.

### Port Call map kit — `terroir/_assets/port-call/` (Port Call only, added to 2026-09-08)
The supplier map, its cards and the shell that sits over them: `port-call-vars.css` · `port-call.css` ·
`port-call-card.css` · `port-call-render.js` (renders `#pcv-map`, `#pcv-legend`, `#pcv-berths` and the
three `#pcv-list-*` bands from `window.PCV_DATA` / `PCV_CONFIG`) · **`port-call-shell.css` +
`port-call-shell.js`** (new: the search bar, the three-angle switcher and the private keep-list heart,
injected over the rendered cards). Leaflet from unpkg.
**This kit is Port Call's own and shares no file with `terroir/_assets/guide/`.** The separation that
matters is purpose: Port Call is a tool for work, Terroir a document for exploring a place. The
graphic-map ban on Port Call was lifted by the founder on 2026-09-08; the framing ban was not.
⚠ The renderer already draws a public vote heart in the card's right-hand column, so the private
keep-heart is positioned on the LEFT. Do not move it back.

### Port Call set — `assets/css/port-call-content.css` (Port Call template only)
Port Call's components live in their own stylesheet, not `style.css`: `pc-quicknav` (anchor nav) · `pc-funfact` (hard-fact bar) ·
`pc-quickmap` (the text-table map — never a graphic) · `pc-kicker` (section kicker) · `pc-pullq` (flat pull-quote) ·
`three-berths` + `tb-col` (berth trio) · `pfold` / `sfold` (supplier/section `<details>` folds, `pfold__name/__hook/__chev/__body`) ·
`cau cau--high/--med` caution pills (`data-fix` carries the workaround). Copy exact markup from `templates/port-call.html`;
the same never-hand-roll rule applies.

---

### Technique v2 — `tq-*` (template 02 only, added 2026-09-28)
The founder's redesign brief for Technique: *"a cooler design… smart and concise… straight to the point… an animation to show the visual points."* Reference build: `articles/freezing-protein.html`. Tokens only (ink, paper, sea; the id-card navy + gold for the hard line), square blocks, no gradients.
```html
<ol class="tq-steps"><li><p class="tq-step__do">Seal it flat.</p><p class="tq-step__why">Why, one or two sentences.</p><span class="tq-step__num">≤ 5 cm</span></li></ol>
<div class="tq-scale"><div class="tq-scale__row tq-scale__row--band|--law"><span class="tq-scale__num">−1 to −5 °C</span><span class="tq-scale__what"><strong>Zone.</strong> What happens.</span></div></div>
<div class="tq-line"><p class="tq-line__eyebrow">The hard line · where</p><p class="tq-line__num">−20 °C × 24 h</p><p>The rule.</p></div>
<figure class="tq-bars" style="--max:24"><figcaption class="tq-bars__legend"><span class="tq-key tq-key--a">a</span><span class="tq-key tq-key--b">b</span></figcaption>
  <div class="tq-bars__row"><p class="tq-bars__label">Context</p><p class="tq-bars__note">Weak point.</p><div class="tq-bars__track"><span class="tq-bar tq-bar--a" style="--v:4" title="…">4 mo</span><span class="tq-bar tq-bar--b" style="--v:12" title="…">12 mo</span></div></div></figure>
<div class="tq-breaks"><div class="tq-break"><p class="tq-break__see">Symptom</p><p class="tq-break__why">Why</p><p class="tq-break__save">Save</p></div></div>
<div class="tq-duo"><div class="tq-duo__cell"><p class="tq-duo__label">At sea</p><p>…</p></div><div class="tq-duo__cell"><p class="tq-duo__label">On charter</p><p>…</p></div></div>
<figure class="tq-explainer" id="fx">… stage (poster SVG + labels SVG) · controls (play, range, phase) · gauge SVG · two-column readout · figcaption</figure>
```
- **Bars:** the value is always printed and every bar carries a `title`; series a is an outline, series b solid sea, so identity never rests on colour. The inline `--v`/`--max` custom properties are the one lock-safe inline, as with `--tw-accent`.
- **Breaks** replace the three-column data-table, which crushed on a phone; the row labels (You see / Why / The save) are drawn by CSS.
- **Explainer:** the frame is shared; each explainer brings its own scene script (`assets/js/<slug>-explainer.js`, three.js via the importmap). Motion lock applies.
- `lint.mjs` counts every `<div class="tq-…">` as a visual beat.

### The notebook set — `assets/css/notebook.css` (rebuilt templates only, added 2026-12-28)

One signature device per template, as new classes in a second stylesheet. A page gets it with
`<link rel="stylesheet" href="../assets/css/notebook.css">` after the `style.css` link; the rebuilt
templates carry the line and `npm run build` stamps its `?v=` hash. **`style.css` is not edited for this
set**, so no page built before 2026-12-28 changes. A device is used on its own template only.

**01 Ingredient Profile — the specimen label**, above `figure.specimen` (the pen sketch). Eight rows at most.
```html
<dl class="specimen-tag"><dt>name</dt><dd>True bay</dd><dt>latin</dt><dd><em>Laurus nobilis</em></dd><dt>best form</dt><dd>Whole dried leaves</dd></dl>
```
**02 Technique — the steps.** The numeral is drawn by CSS; never type it. Every step carries its reason.
```html
<ol class="steps"><li><strong>Freeze it the day you buy it.</strong> Day one, never day four. <span class="steps__why">Why: the cold holds it as it is that day.</span></li></ol>
```
**03 Heritage — the chronicle and the legend.** One legend per piece; the story as it is told goes inside `<s>`.
```html
<ol class="chronicle"><li><time>1324</time> The king's officers record the consuls of the fishermen.</li></ol>
<p class="legend"><span class="legend__tag">The legend:</span> <s>the story, as it is told.</s> What the record holds.</p>
```
**04 Study Decoded — the library slip and the checked line.** Stamps: BENCH ONLY · ANIMALS ONLY · ONE SMALL TRIAL · TRIALS AGREE. The row "not tested" is mandatory.
```html
<div class="slip"><span class="slip__stamp">BENCH ONLY</span><p class="slip__mark">Grade C: laboratory only, no people</p>
  <dl><dt>tested</dt><dd>…</dd><dt>not tested</dt><dd>…</dd><dt>paid by</dt><dd>…</dd><dt>paper</dt><dd>…</dd><dt>by</dt><dd>…</dd></dl></div>
<p class="checked">Checked on 28 December 2026. How each source was read. Corrections on record.</p>
```
**06 Supply Alert & Forecast — the ticket.**
```html
<div class="ticket"><p class="ticket__what">EU butter, anonymous 82% block</p>
  <dl><dt>price</dt><dd>…</dd><dt>window</dt><dd>…</dd><dt>do</dt><dd>…</dd><dt>keeps</dt><dd>…</dd></dl>
  <p class="ticket__date">Figures as of 25 August 2026. Source: …</p></div>
```
**07 Career & Industry — the ledger.** Three columns: the post, the money exactly as the source prints it, the source.
```html
<table class="ledger"><thead><tr><th>Post, yacht</th><th>Base per month</th><th>Source</th></tr></thead>
  <tbody><tr><td>Sole chef, under 30 m</td><td>€4,500–6,000</td><td>Guide, 2026</td></tr></tbody></table>
```
**08 Galley Operations — the ticks.** A line that opens a new place or moment is a `ticks__stage`.
```html
<ul class="ticks"><li class="ticks__stage"><span class="ticks__when">At the tailgate</span> Probe every chilled crate before it moves.</li><li>Write the reading on the cardboard.</li></ul>
```
**09 Port Call — the chart**, above the map (`div.pcv-map-wrap` > `#pcv-map` + `#pcv-legend`).
```html
<table class="chart"><thead><tr><th>For</th><th>Where</th><th>When</th><th>Note</th></tr></thead>
  <tbody><tr><td>fish</td><td>Venue, street</td><td>Mon–Sat 07:00–15:00</td><td>The one thing to know.</td></tr></tbody></table>
```
**10 Equipment Review — the verdict and what was tested.** BUY and SKIP only. Every `tested` cell after the first repeats its column heading in `data-h`, which is what a phone shows.
```html
<div class="verdict"><p><span class="stamp">BUY</span> Type, make and model, for what: the measured reason.</p>
  <p><span class="stamp stamp--skip">SKIP</span> Type, make and model: the reason.</p></div>
<table class="tested"><thead><tr><th>Board</th><th>Price</th><th>Lets go at</th></tr></thead>
  <tbody><tr><td>Synthetic rubber</td><td data-h="Price">$140</td><td data-h="Lets go at">not before 45°</td></tr></tbody></table>
```
**11 Weekly Brief — the log.** Three to five entries.
```html
<dl class="log"><dt>Vacuum-packed raw fish</dt><dd>What the source says, with its name, date and figure. What to do.</dd></dl>
```
**12 Essay — one sentence set apart.** Once per piece, in the essay's own words.
```html
<p class="pull">The sentence the argument turns on.</p>
```
**Shared.** What changes on a yacht, in one fixed place (the tag may read "In port."), and the slot only Arnaud fills.
```html
<p class="onboard"><span class="onboard__tag">On board.</span> One or two sentences.</p>
<p class="hand">His words only.</p>
```
**Page rhythm.** The file also sets the paragraph spacing, the heading margins, and a smaller masthead and
header on phones, for the pages that link it. It is a proposal for the whole site: moving it into
`style.css` changes every article, and waits for the founder.

**What a rebuilt template no longer writes** (the CSS stays in `style.css` for the older pages):
`article-toc`, `p.kicker`, `divider`, `note--key`, `note--science`, `note--warning`, `note--quote`, `glance`,
`id-card`, `citation-card`, `pair-cards`, `tiles`, `fold--specimen`, `heritage-timeline`, `signal-board`,
`forecast-scorecard`, `payslip`, `tw-*`, `galley-plan`, `verdict-chip`, `cook-this-port`, the `tq-*` rail,
scale and break rows (the `tq-explainer` figure stays), and the Port Call cards by time (`#pcv-berths`,
`#pcv-list-*`). The Recipe Blueprint (05) is untouched: `rcp-*` and the galley card stay locked.

---

## Rules of use (the lock)
1. **Never hand-roll a card or invent a class.** If a block doesn't exist above, use the closest locked one or a
   plain `<p>` — do not improvise inline styles. (The 2026-06-19 founder ruling: use the locked depth-block classes,
   never hand-roll.)
2. **One idea per block; SIGNAL only.** No stacked boxes; short stays short. Build the scannable spine (boxes +
   bold lead-ins + h2s alone tell the whole story); ≤~150 words of prose before a visual beat re-grabs the eye.
3. **Vary the devices piece to piece** — predictable = invisible. Rotate which blocks you use.
   The fixed points: **`.sous` opens Technique, Study Decoded and Equipment Review** (founder ruling
   2026-09-08) and the closing takeaway box is retired everywhere (founder rule 2026-09-05). Answer
   first, argue after.
4. **Evidence:** primary peer-reviewed source + visible grade in a `citation-card`; never reference books alone.
   Dual grade where it applies (absorption · clinical).
5. **Match the latest `style.css`** — if a class here ever changes live, the live stylesheet wins; re-capture and
   update this file. Don't fork the look.
6. Banned words (DNA): delicious · yummy · mouthwatering · elevated · curated · artisanal (as marketing) ·
   superfood · game-changer · hack. No emoji (functional ★/✓/⚠ glyphs tolerated).
7. **Never use a bright box fill.** Use the theme-aware locked classes (`note--*`, `summary-box`) — they auto-dim
   in dark mode and stay faint in light. If you must use an inline `style="background: #…"`, only the colour CUE
   matters; the stylesheet now lays a paper veil over every light inline fill (`#a..`–`#f..`) in light mode and
   retints it to a dark panel in dark mode, so it can never glare on a phone. Don't fight this with inline
   `!important`, and don't add hex-by-hex overrides to the CSS — the rule is structural and covers all colours.
8. **On a rebuilt template (2026-12-28) rules 2 and 3 read differently.** One signature device, one box
   at most, no paragraph over 130 words, and the device does not rotate: it is what makes the template
   itself. See *The notebook set*.

*Reference draft using the full set: `_drafts/draft-the-pairing-does-the-healing.html`.*

---

## Motion lock

Motion is **opt-in and single-purpose**. The whole grammar:

- A technical drawing may **draw itself ONCE** (≤2.5 s, ease-out) when it enters the viewport, then rest.
- **Interactive figures may re-render on scrub** — motion in direct response to the reader's hand, nothing else.
- Everything **pauses off-screen** (IntersectionObserver) and **collapses to the final frame** under
  `prefers-reduced-motion`.
- **No loops, no parallax, no autoplay video.**
- **The smart explainer** (three.js, lit real-time 3D, reader-driven Play, self-explanatory paused frame) is sanctioned for techniques AND science mechanisms — *when it speaks*, never as decoration (founder rule 2026-08-24; full spec in `templates/the-method-technique.html` + META-PROMPT).
- Pencil figures: ink `#131312` on paper `#F6F5F1`.
- The shared helper is `assets/js/litto-sketch.js` — use it; don't re-implement the draw-on.

---

## Anti-drift — keep this file true (re-verify)
> This is a **snapshot** of a stylesheet that keeps shipping. It is only trustworthy if re-synced. **Last
> verified against the live `style.css` on 2026-07-03.** If you've edited the design
> system, or it's been a while, re-verify before trusting the markup above:

```bash
# 1. pull the live stylesheet
curl -fsSL https://www.littoralicious.com/assets/css/style.css -o /tmp/litt-live.css

# 2. list every locked component class still present (should match this doc)
grep -oE '\.(summary-box|article-toc|term-pop|pair-card|fold|note|glance|id-card|citation-card|divider|register-ladder|heritage-timeline|cook-this-port|data-table|term|highlight|kicker|galley-plan|science-box|article-toc|article-sources|signal-board|signal-ledger|forecast-scorecard|tw-case-grid|tw-hub-grid|tw-band-ladder|rcp-[a-z]+)[a-z0-9_-]*(__[a-z-]+)?(--[a-z-]+)?' /tmp/litt-live.css | sort -u
# (Port Call classes live in assets/css/port-call-content.css — check that file, not style.css)
# (the notebook set lives in assets/css/notebook.css: specimen-tag, steps, chronicle, legend, slip, ticket,
#  ledger, ticks, chart, verdict, stamp, tested, log, pull, onboard, hand, checked)

# 3. confirm the auto-labels haven't changed
grep -A1 -E '\.note--(key|science|action|warning)::before' /tmp/litt-live.css | grep content:
```
If a class was renamed/removed or a label changed, **the live stylesheet wins** — update this file and bump
the "Last verified" date. If a *new* block appears in the CSS, add its markup here. Never let a draft use a
class this file can't confirm exists live.
