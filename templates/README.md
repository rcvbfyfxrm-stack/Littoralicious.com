# Article templates

Each file is one of the publication's **fixed templates**. You never invent a layout —
pick a template, fill the body, ship. `node tools/new.mjs --template <name>` copies the
file, generates the `<head>` (canonical + OG + Twitter + JSON-LD), fills the meta strip,
and adds a draft entry to `data/articles.json` (category + subtag default per template).

## The first law is built in

Eleven of the twelve were **rebuilt on 2026-12-28** (founder: *"more unique, more direct, less long, more
clear… the bible of yachtchefs… better design while keeping kind of notebook feeling. make each template
better more unique of its own."*). The Recipe Blueprint (05) is locked and was not touched.

Each rebuilt template opens on **its own device** and no other template uses it. The body comment of each
file gives its spine, its word budget (a ceiling), its identity (opening, signature, pro-hook, forbidden)
and the rules headed *AUTHENTIC, AND NOT AI*. What every rebuilt template shares:

- the `sous` line on Technique, Study Decoded and Equipment Review only (founder ruling 2026-09-08);
- headings that say something about their section, with no line under them and no numbers between sections;
- one box at most, the move (`note note--action` with its own label); one `<mark>`; `term` definitions;
- a source named in the sentence or behind a numbered `ref` marker, never in brackets; sources folded at the foot;
- `p.onboard`, the one fixed place for what changes on a yacht, used only when something true follows;
- no contents list, no pull-quote box, **no closing takeaway box** (retired 2026-09-05);
- the slot *In Arnaud's hand*, which a drafting routine never fills.

The devices live in `assets/css/notebook.css`, which every rebuilt template links after `{{HEAD}}`.
`style.css` is unchanged. Contracts: `content/DESIGN-LOCK.md` → *The notebook set*.

## The 12 templates (+ shell helpers)

| `--template` | # | Section | Budget | Its device | For |
|---|---|---|---|---|---|
| `shore-larder` | 01 | Ingredients | 1,600 words | the specimen label + the sketch | Ingredient Profile — what to buy, how to keep it, how to use it, what the trade has wrong. Reference: `bay-leaf` |
| `the-method-technique` | 02 | Techniques & Recipes | 1,350 | the steps, each with its reason | Technique — the steps, the mechanism (the explainer when it moves), the numbers. Not a recipe. Reference: `freezing-protein` |
| `littoral-heritage-article` | 03 | Heritage | 1,400 | the chronicle + the legend struck through | Heritage — what the documents show, how it is made and served. Reference: `bouillabaisse` |
| `the-evidence` | 04 | Food Science | 450 | the library slip | Study Decoded — one paper, what it shows and what it cannot. Reference: `sourdough-arabinoxylan` |
| `recipe-blueprint` | 05 | Techniques & Recipes | 8–15 min | the `rcp` engine + galley cards | Recipe Blueprint — the recipe. **LOCKED** |
| `signal-fire` | 06 | Industry & Ports | 600 | the ticket | Supply Alert & Forecast — one product, one dated number, one order, the falsifier. Reference: `butter-freezer-window` |
| `trade-winds` | 07 | Industry & Ports | 1,400 | the ledger | Career & Industry — the published figures and the rule behind them. Reference: `what-yacht-chefs-earn-2026` |
| `tight-ship` | 08 | Techniques & Recipes | 1,000 | the ticks | Galley Operations — ONE job, as the list a chef works down. Reference: `provisioning-day` |
| `port-call` | 09 | Industry & Ports | 1,300 | the chart over the supplier map | Port Call — provisioning only, on Port Call's own map kit. Reference: `palma` |
| `the-locker` | 10 | Techniques & Recipes | 1,100 | the verdict stamps + what was tested | Equipment Review — the verdict first. Reference: `cutting-board-verdict` |
| `weekly-brief` | 11 | Industry & Ports | 900 | the log | Weekly Brief — the week item by item, and the open calls. Reference: `weekly-brief-2026-08-28` |
| `essay` | 12 | Industry & Ports | 1,100 | the plain page + one sentence set apart | Essay — an argument, a ranking explained. Never the way out of a template that fits. Reference: `the-50-best-what-the-list-measures` |

Short is the rule. A deeper piece is written only on a special topic the founder has named (sourdough so far).

Shell helpers (not article types): `standard.html` (generic fallback), `section.html`
(builds the section index pages), `og-image.html` (the social-image source).

## Placeholders the scaffolder fills

`{{HEAD}}` (generated SEO head) · `{{TITLE}}` · `{{SUBTAG}}` (shown in the article meta) ·
`{{DATE}}` · `{{READ}}` · `{{LEDE}}` · `{{SLUG}}`. Everything between `BODY:BEGIN` / `BODY:END`
is yours to write. Keep the masthead, footer, head tokens, and design tokens identical across
templates — only the BODY differs.

## Example

```bash
npm run new -- --slug pizza-napoletana --title "Pizza Napoletana: Poolish, 48h Cold Ferment" \
  --template recipe-blueprint --read 11
# category + subtag auto-set from the template; write the body, fill the json, npm run publish
```

## Before the rebuild

The pages built before 2026-12-28 keep their components (the sum-up, the kickers, the pull-quotes, the
specimen case fold, pairing cards, tiles, the Signal Board, the payslip, the Technique v2 rail, the
historical arrow, the Port Call cards by time). Their CSS stays in `style.css` and their contracts stay in
`content/DESIGN-LOCK.md`. Do not write them on a rebuilt template.

**`[data-open-lab]`** — any article can point at a Spoon Lab tool that has no page yet:
`<a href="#some-id" data-open-lab>Pairing Wheel</a>` opens the lab panel. The handler lives in
`assets/js/tools-widget.js`; the `href` is the no-JS fallback, so make it a same-page anchor and the
reader stays where they are. Inline links in article prose carry **no decoration site-wide** — wrap a
link the reader is meant to find in `<strong>`.

Sketch generator for the Ingredient Profile: `_pencil-art/galley-sketches/sketch.py`.
