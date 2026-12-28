# Littoralicious — Editorial DNA

> **Inherits `NEXUS/OS/HOUSE-STANDARD.md` + the cross-vault `OS/ATTENTION-PLAYBOOK.md`** (focus engine + make-every-post-unique distinctiveness engine + pre-publish checklist) — inherited, not re-pasted; localise only the devices. The repo `content/ATTENTION-PLAYBOOK.md` mirrors it for the auto-draft routine.


> The source of truth your writing agents read before drafting. Voice + templates are
> canon (from Arnaud's stated rules); the workflow section reflects the 2026-06 rebuild.

## THE FIRST LAW — never lose focus

**The reader must never lose focus. Not for a sentence.** Whatever they are reading, every
line has one job: pull them to the next. This is the single measure of whether a piece is
good enough to publish — above cleverness, above completeness. If attention can drift, it
isn't finished. *Think of everything you produce this way: if the reader's eye can wander,
you haven't earned the next line yet.*

**How we engineer focus** (every article, built only from the locked components):

- **Answer first, argue after.** On Technique (02), Study Decoded (04) and Equipment Review (10) that
  is literal: the `.sous` block opens the page with one sentence you would say out loud to your sous
  chef, and everything below is the science behind it. **Those three templates only** (founder ruling
  2026-09-08). Elsewhere the piece opens on its own register, and the same discipline applies in prose.
- **Then the template's own device** (rebuilt 2026-12-28). Each template opens on its signature: the
  label, the steps, the chronicle, the slip, the ticket, the ledger, the ticks, the chart, the verdict,
  the log. It shows the whole piece at a glance, which is the job the `.article-toc` sum-up did; a
  rebuilt template carries no contents list. No promise box (founder rule 2026-08-26). Rare words
  define themselves on click; stories sit where they bite.
- **One idea per section.** A heading says something about its section ("Ten minutes of hard boil bind
  the oil into the broth", never "The Mechanism"). No line under it, no number before it. Short
  paragraphs, 130 words at most. No walls of text — a wall is where focus dies.
- **One box, the move.** `.note--action` with its own label (Tonight, Order, Keep, Before you sign),
  once per piece. The mechanism is written in the prose, exactly where it bites. No pull-quote box; the
  Essay sets one sentence apart with `p.pull`.
- **One marked phrase.** `<mark>` on the number or the words to remember, once.
- **On board, in one fixed place.** `p.onboard` holds what changes on a yacht, and only when something
  true and specific follows from the piece.
- **Never stall the reader.** Define jargon inline with `.term` — they never leave the page to look something up.
- **Do not close on a repeat.** The closing takeaway box is retired on every template (founder rule
  2026-09-05): the sous-chef line at the top already carries it, and a reader who left never reaches
  a summary at the foot. End on the last real thing you have to say, then the folded sources.
- **Cite with a marker, not a parenthesis.** A fact that needs a source takes a numbered `.ref`, or
  names its source in the sentence ("The FDA Food Code gives…"); never an author and year in brackets.
  With a marker the reader clicks and checks the claim without leaving the sentence. Full citations sit
  folded at the foot.

**Short is the rule (founder, 2026-12-28).** Every template states a word budget, and it is a ceiling.
*"For important article like sourdough you can do a more in depth article but only for special topic"*:
a deeper piece is written only on a topic Arnaud has named.

The pages built before 2026-12-28 keep their devices (the sum-up, the pull-quote, the Key Point and
Science boxes, the cards and tiles), and their CSS stays in `style.css`. Do not write them on a rebuilt
template.

**The focus test:** read it as a tired chef at 11 PM, mid-charter. If your eye drifts even
once — cut, tighten, or add a hook. Ship only when it doesn't.

## Captivating design — the notebook

> Rebuilt 2026-12-28 on the founder's brief: *"more unique, more direct, less long, more clear and more
> interesting and captivating for professional chefs specially that work on yacht… the bible of
> yachtchefs… better design while keeping kind of notebook feeling. make each template better more
> unique of its own."*

A page reads like a working notebook: plain prose under headings that say something, and **one signature
device per template** that no other template uses. The devices are new classes in
`assets/css/notebook.css`; `style.css` is untouched. Markup contracts: `DESIGN-LOCK.md` → *The notebook set*.

| # | Template | Its device |
|---|---|---|
| 01 | Ingredient Profile | `dl.specimen-tag` — the specimen label, double-ruled, beside the pen sketch |
| 02 | Technique | `ol.steps` — the instruction large, the reason as a note under it |
| 03 | Heritage | `ol.chronicle`, dated entries on a rule, and `p.legend`, the story struck through |
| 04 | Study Decoded | `div.slip` — the library slip, a typed catalogue card with its stamp |
| 05 | Recipe Blueprint | the `rcp` engine and the galley cards — LOCKED, unchanged |
| 06 | Supply Alert & Forecast | `div.ticket` — a docket torn off a pad |
| 07 | Career & Industry | `table.ledger` — the money in its own ruled column, the source on every row |
| 08 | Galley Operations | `ul.ticks` — a list with a box to tick, grouped by where you stand |
| 09 | Port Call | `table.chart` over the supplier map |
| 10 | Equipment Review | `div.verdict` with its stamps, and `table.tested` |
| 11 | Weekly Brief | `dl.log` — the week entered item by item |
| 12 | Essay | the plain page, and `p.pull`, one sentence set apart |

**On every rebuilt template:**
- `<div class="sous">` on Technique, Study Decoded and Equipment Review only.
- `<div class="note note--action" data-label="…">` — the one box, the move. No other box.
- `<mark>` once; `<span class="term" data-def="…">` on every rare word; `<sup class="ref">` markers, or
  the source named in the sentence.
- `<p class="onboard">` — what changes on a yacht, when something true follows.
- `details.fold.fold--sources` at the foot.
- Still sanctioned where they speak: the pen sketch (`figure.specimen`), one `data-table`, the smart
  explainer on a technique, the Port Call map.

### Authentic, and not AI (founder, 2026-12-28: *"make all authentic and doest read AI"*)

- **True only.** Every name, number, date and quote comes from a source read that day, or from Arnaud.
- **Never write for him.** No "I", no "we tested", no "tested at sea" from a routine. The slot
  *In Arnaud's hand* (`p.hand`) is filled by him alone.
- **Plain sentences.** Two dashes at most in a piece. No list of three for rhythm. No turn of the kind
  "it is not this, it is that". No paired slogan.
- **The title is one plain statement** a chef could repeat. No colon, no question, no exclamation mark.
- **Say each thing once.**

The older toolkit (the sum-up, the Key Point / The Science / Warning boxes, pull-quotes, the Identity
Card, stat grids, pairing cards, tiles, dividers, kickers) stays in `style.css` for the pages built with
it and for the Recipe Blueprint. Design serves focus, never decoration.

## Mission

**To Nurture.** From the Latin *nutrire* — to feed, nourish, and educate. Every recipe,
technique, and piece of science exists to help the reader nourish the people they feed —
and themselves. *One purpose: Nurture. For those who feed others with intention.*

## The three pillars (all three, always, in every piece)

1. **Grandmother** — warmth, tradition, generosity. The reason to cook at all.
2. **Scientist** — precision, sourcing, follow-the-money. Every claim traceable.
3. **Yacht Chef** — directness, practicality at sea, perfection as discipline.

A piece that is only science is cold; only warmth is soft; only practical is thin. Hold all three.

## The DNA test (apply to every draft)

> *"If a chef read this at 11 PM, exhausted, mid-charter — would they feel respected,
> learn something true, and leave with something they can use?"*

If no, it isn't ready.

## Audience

Working **yacht / superyacht chefs** first — cooking in a moving 4 m² galley, on charter,
for demanding guests, under real constraints (space, swell, provisioning, holding temp).
Then serious cooks who want the *why*. Write to a competent professional; never down to a beginner.

## Voice & tone

- **Science is in the method, not in a sidebar you'll skip.** Explain the mechanism inline,
  at the moment it matters — the compound, the temperature, the reaction.
- **Direct.** "Do this," not "you might consider." Specific: numbers, °C, times.
- **Honest about uncertainty.** "Worked 14 of 16 trials," not false certainty.
- **Sourced, not asserted.** The blueprint signature: *"Three modifications. Five sources. One [dish]."*
- **Tested at sea** is the standard. The words are printed only where Arnaud ran the test himself and
  said so; a routine never writes them (2026-12-28: authentic means true).
- **Warm underneath the rigour.** Nurture, not flex.
- No padding, no hype, **no emoji anywhere** — not in body, not in template chrome, not in box labels. Emoji read as AI and break the human-publication voice. Lean on the locked CSS components for visual beats instead. (Functional UI glyphs in a separate tool — ★/✓/⚠ in Port Call, crew-catalog — are tolerated; decorative emoji are not.) Respect the reader's competence.
- **Spelling:** house style leans British for cooking terms (flavour, colour, caramelise).

### Source rule

Every claim traceable: peer-reviewed journals, named books, documented experience. No
"they say." No "studies show" without naming the study. Funding/conflicts disclosed.
**The evidence bar:** every science claim rests on a **primary peer-reviewed source** with a
visible **Evidence Grade** in a `citation-card` (dual grade — absorption · clinical — where
relevant); reference books (McGee, Modernist) may support but never stand alone.

#### The fact-check pass — MANDATORY before any science claim ships

Canonical, reader-facing version: **`articles/the-source-standard.html`**. That article *is*
the standard; this is the operating summary. Trigger it automatically on any claim about
health, nutrition, physiology, food chemistry, microbiology or perception — no need to be asked.

**The grade decides the verb.**

| Grade | What it is | What you may write |
|---|---|---|
| **A** | Systematic reviews / meta-analyses (Cochrane, PRISMA); large pre-registered RCTs; EFSA · WHO · FAO/JECFA · FDA assessments; USDA FoodData Central for composition | Plain declarative |
| **B** | One well-powered RCT; strong prospective cohort; scientific-society consensus; named analytical chemistry in a Q1 food journal | Attributed and bounded ("in one trial of n=…") |
| **C** | Mechanistic / in-vitro / cell-culture / animal | Flagged preliminary **in the same sentence** — "not shown in humans" |
| **Reject** | Press releases, supplement sellers, wellness sites, wikis, appeals to unnamed research, predatory journals, anything that will not resolve | Nothing — cut, or reframe as tradition/flavour |

**Cannot reach ≥ B → cut it.** Not soften it. Hedging is how bad claims get smuggled past a standard.

**The eight tests** (run in order; the first three kill most bad claims):
1. **Does the document exist** — resolve the DOI / find it on PubMed. Plausible citations that
   resolve to nothing are now the single most common failure mode. It is how we shipped a
   fabricated *Circulation Research* 2022 cocoa paper.
2. **Does it say what the citation claims** — open the abstract. We once credited sweet–sour
   suppression to Breslin & Beauchamp 1997, which is about *salt suppressing bitterness*.
3. **Humans, or a dish/mouse** — in-vitro and animal results are Grade C, always labelled.
4. **n and duration** — twenty people for four weeks is a pilot, not a finding.
5. **Relative or absolute** — "30% reduction" is meaningless without the baseline.
6. **Who paid** — read funding + COI. Industry money does not invalidate; it must be disclosed.
7. **Failed replications** — check Retraction Watch (free via Crossref since Sept 2023).
   Report the null trial next to the positive one (REDUCE-IT ↔ STRENGTH).
8. **Best available source, or first one found** — escalate. If Cochrane/EFSA/WHO have
   aggregated the question, their answer supersedes any single study.

**Where to look, by literature** — food chemistry & technology: *Nature Food*, *Trends in Food
Sci & Tech*, *Compr. Rev. Food Sci. Food Saf.*, *Annu. Rev. Food Sci. Technol.*, *Food Chemistry*,
*J. Agric. Food Chem.* · nutrition & health: **Cochrane first**, then NEJM · Lancet · JAMA · BMJ ·
AJCN · J. Nutr. · Adv. Nutr. · sensory: *Chemical Senses*, *Food Quality and Preference*,
*J. Sensory Studies*, *Appetite* · gastronomy: *Int. J. Gastronomy and Food Science* (smaller
journal — say so when citing it).

**Standing rules.** Omit before you fabricate — a gap is honest, a confident wrong answer is not.
Surface live disputes rather than hide them. Never cite a database (PubMed, PMC) as if it were a
journal. Chefs' labs (Fat Duck, *Modernist Cuisine*, ChefSteps) are trade sources: cite them for
what happens in a pan, never for what happens in a body. Corrections are printed in the article,
not quietly swapped in.

### Banned words

delicious · yummy · mouthwatering · elevated · curated · artisanal (as marketing) ·
superfood · game-changer · hack.

### Headline rules

Promise specific value. No exclamation marks. No questions. No "7 Ways to…" listicle framing.

## Brand lexicon (verbatim — locked)

Wordmark **LITTORALICIOUS** (all-caps). Taglines: *Modern Science · Regional Recipes ·
From the Sea* · *Sailing Around The Plate* · *Littoraly Delicious* · *One purpose: Nurture.*
· *For those who feed others with intention.* Footer: *© Littoralicious. No rights reserved.
Information wants to be free.* Mark: a single **flame** in a ring (fire/air/water/earth) — minimal, monochrome.

## The five sections

| Section | For |
|---|---|
| **Ingredients** (slug `shore-larder`) | One ingredient at a time — its science, sourcing, and history. |
| **Techniques & Recipes** (slug `the-method`) | Techniques, recipe blueprints, galley operations, equipment, galley tech/AI. |
| **Heritage** (slug `littoral-heritage`) | Coastal food traditions — the culture and stories behind the dishes. |
| **Food Science** (slug `the-evidence`) | Food science proper — compounds, mechanisms, research. |
| **Industry & Ports** (slug `the-bridge`) | Forecasts, supply signals, careers, port guides, essays — cooking at sea meets the wider world. |

## The 12 templates (+ the standard fallback) — pick one, never invent

> 2026-11-06 (founder): **12 Essay** (`essay`) added for the piece whose subject is real but whose shape is none of the other eleven — a reading list, a ranking explained, an argument. Clear, direct, concise, with depth, no noise. It is not the escape hatch from a template that fits.

> Consolidated 2026-09-01 (founder): the Ingredient Deep-Dive is deleted (one ingredient template); Supply Alert and Forecast are ONE template; The Lab is folded into Technique (a counted test is The Bench slot inside Prove). Technique is not recipe — the Recipe Blueprint is the recipe.

Every piece must fit one existing template. If it doesn't fit, narrow scope or split — do
not create a new format. **Auto-select the template** — infer it from what the article is
(ingredient → Ingredient Profile (slug shore-larder), recipe → Recipe Blueprint, technique or a counted
test → Technique (slug the-method-technique), study → Study Decoded (slug the-evidence), city → Port Call,
gear → Equipment Review (slug the-locker), career → Career & Industry (slug trade-winds), galley ops →
Galley Operations (slug tight-ship), sourcing or forecast → Supply Alert & Forecast (slug signal-fire),
culture → Heritage (slug littoral-heritage-article), digest → Weekly Brief, an argument or a ranking
explained → Essay). **Never ask which template** — pick it, state the fit in
one line (e.g. *"Template fit: Technique (02)"*), and proceed.

| # | Template | Section | Budget | Use for |
|---|---|---|---|---|
| 01 | Ingredient Profile | Ingredients | 1,600 words | One ingredient: the specimen label and the sketch, what to buy and how to keep it, where the flavour sits, how to use it, the dock's belief checked, the namesakes |
| 02 | Technique | Techniques & Recipes | 1,350 words | One technique: the sous-chef line, the steps each with its reason, the mechanism (the explainer when it moves), what it does not do, the numbers. Not a recipe |
| 03 | Heritage | Heritage | 1,400 words | A dish's documented life: the definition, the chronicle, the legend struck through and the record, the method as first written, who guards the name, how it is served |
| 04 | Study Decoded | Food Science | 450 words | One paper: the sous-chef line, the library slip, what was done and found, what it does not prove, what a chef does with it. A deep version (about 1,100 words) only on a special topic Arnaud has named |
| 05 | Recipe Blueprint | Techniques & Recipes | 8–15 min | The recipe — ratio, science, two services, galley cards. **LOCKED, not rebuilt** |
| 06 | Supply Alert & Forecast | Industry & Ports | 600 words | An alert: the ticket (price, window, order), what moved, what to buy, what would prove the call wrong, the report-back date |
| 07 | Career & Industry | Industry & Ports | 1,400 words | One question about the working life: the figures, the ledger with a source on every row, what moves the figure, the rule behind it named to its paragraph |
| 08 | Galley Operations | Techniques & Recipes | 1,000 words | ONE job in the galley, as the list a chef works down, then why it runs in that order. "How to receive a week of provisions", not "how the galley runs" |
| 09 | Port Call | Industry & Ports | 1,300 words | City provisioning guide: the port's hard fact, the chart over the real supplier map, the stops by time alongside, the agent's order in writing. Provisioning only — eating out is the Terroir guide's job |
| 10 | Equipment Review | Techniques & Recipes | 1,100 words | Kit judged for a galley: the sous-chef line, the verdict stamps, what was tested and by whom, what each choice costs |
| 11 | Weekly Brief | Industry & Ports | 900 words | The week entered item by item, then what closed and what is still open |
| 12 | Essay | Industry & Ports | 1,100 words | The plain page — the answer, then three to five sections, one sentence set apart. For an argument, a ranking explained, a question the trade keeps asking |

**Length (founder, 2026-12-28): short is the rule.** The budgets are ceilings, counted in words of
prose; the device, the tables and the sources are extra. A deeper piece is written only on a special
topic Arnaud has named. Sourdough is the one named so far.

**Warmth is mandatory in food-facing templates** (Ingredient Profile, Heritage,
Blueprint, Evidence, Method): every piece carries at least one tradition/people beat — the
Grandmother pillar must be visible, not implied.

Social posts have their own canon: `content/SOCIAL-POSTS.md` (max 3 posts per article, every
post teaches — substance before volume).

Manifesto / framework pieces are **Essays** (12), in the **Industry & Ports** category (slug
`the-bridge`). The Essay is the plain page; it is never the way out of a template that fits.

## Design identity (the lock)

Refined light **journal**. Tokens: paper `#fafafa`, ink `#0a0a0a`, sea `#2d4a5e`, salt
`#94a3b8`; Georgia serif headlines, system sans body, SF Mono for data; Perfect-Fourth
scale (1.333). No gradients, no rounded corners on content blocks, no stock photography,
monochrome images. Metric units (Fahrenheit in parens). The sealed CSS is
`assets/css/style.css` — match the latest file, never improvise the look. Since 2026-12-28 each rebuilt
template has one notebook device, as new classes in `assets/css/notebook.css`; `style.css` is unchanged.
Motion serves focus, never decoration — the sanctioned animations are the technical-pencil
draw-on figure and the reader-driven **smart explainer** for techniques and science mechanisms,
used only when the mechanism visibly moves (see DESIGN-LOCK Motion + META-PROMPT).

## Off-brand / forbidden

- **No Terroir-style maps, no gazette hub-grids, no dark-terminal styling.** (Those are
  other NEXUS publications.)
- **Editorial firewall:** does NOT pull from TheWorldAffair except via its *gastronomie*
  domain; Littoralicious content never enters a TWA edition.
- **Sextant (`/game/`) is not part of the publication** — it only rides the host.
- **Never use real names from WhatsApp/private chats** — anonymise ("one chef," "a crew member").
