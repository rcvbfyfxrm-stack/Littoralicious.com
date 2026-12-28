# Littoralicious — THE MASTER META-PROMPT

> **Fires on every article** — new draft, rewrite, or final edit; written by a human session or a
> routine. This file is the PROTOCOL: it sequences the canon into one gated pipeline and adds two
> laws of its own (the Learning Contract, the Template Identity Grid). It does not replace the canon:
> voice/truth live in `DNA.md`, attention mechanics in `ATTENTION-PLAYBOOK.md`, markup in
> `DESIGN-LOCK.md`, the evidence bar in `articles/the-source-standard.html`. On conflict:
> HOUSE-STANDARD > DNA > DESIGN-LOCK > this file > the template file. Structure detail (the exact
> beats) lives in each `templates/*.html`; identity (what makes the template unmistakable) lives here —
> if a template contradicts its grid row, fix the template.

## The contract — six promises every article makes

1. **TRUE.** Every claim survives the eight tests; the grade decides the verb; below B is cut, not
   softened. Omit before you fabricate. History gets the same bar as science: named records, dated
   events, documented-vs-legend said plainly.
2. **NEW — even to a professional.** The Learning Contract below. A piece that only tells a
   10-year chef what they already know does not ship.
3. **CAPTIVATING, intro to end.** The first law (never lose focus) + the intention test: nobody
   reads out of duty. The template's opening register (grid below) earns the first 40 seconds;
   every seam re-opens a small gap.
4. **DISTINCT.** Unmistakably its template (signature object present, forbidden moves absent) and
   unlike our own last pieces (sameness audit, gates 0a–0c).
5. **SIGNAL ONLY.** Every block earns attention or dies. The final edit removes roughly a third.
6. **WARM.** The Grandmother pillar visible — mandatory in food-facing templates, recommended
   everywhere. Rigour is the method; nurture is the reason.

## THE OPENING (law) — the sous-chef line on three templates, the template's own device on all

**Founder ruling, 2026-09-08: the sous-chef line belongs to three templates — Technique (02), Study
Decoded (04) and Equipment Review (10) — and nowhere else.** On those, the `.sous` block is the first
thing on the page, before the template's own opening register — one sentence in the imperative, specific, no
hedge, the kind a chef actually says out loud across a galley. The piece then earns it. This is what
makes the Gear Review lead with the verdict, the Technique lead with the whole method in a sentence,
and the Study Decoded lead with the finding rather than the paper.

**It replaced the closing takeaway box on every template** (the old "The one thing" / "Say it at the
pass"). The answer is not repeated at the foot: a reader who needed it has already had it, and a
reader who left never reached the repeat. Do not re-add a closing takeaway.

Founder rule, 2026-08-26: **no template promises what you get before you buy it.** The promise box
(`summary-box "What you'll get"`) is retired from every template; the CSS stays for older pages.

**Since the rebuild of 2026-12-28 the second opening device is the template's own signature** — the
label, the steps, the chronicle, the slip, the ticket, the ledger, the ticks, the chart, the verdict, the
log (grid below). It lands inside the first 150 words and shows the reader the whole piece in one
glance, which was the job of the `article-toc` sum-up. A rebuilt template carries no sum-up; the sum-up
stays on the pages built before the rebuild. The Essay (12) opens on its answer, a plain paragraph.
Never copy another template's opener. `tools/lint.mjs` checks the law, not the box: any locked payoff
device counts, as long as it lands inside ~150 words.

**Three reader devices go with it (same rule, 2026-08-26):**
- **Click-to-define.** Every rare word carries a definition on click — `<span class="term"
  data-def="…">` — written to capture exactly the sense of the word, beautifully, in one or two
  lines. Names with a story (Daphne, the wreath) carry the tale the same way: `data-kind="story"`.
- **No Stories section.** Tales live where they bite — a small `note--quote` box beside the passage,
  or behind the word — never gathered at the end.
- **Pairings are a short list** on the rebuilt Ingredient Profile: five entries at most, two to four
  ingredients each, the reason in a sentence. (`pair-cards` and the Pairing Wheel line belong to the
  pages built before 2026-12-28.)

**The ingredient template (rebuilt 2026-12-28).** `templates/shore-larder.html` is the one ingredient
template; `articles/bay-leaf.html` is the reference build: the specimen label → the sketch → what to buy
and how to keep it → where the flavour sits → the form to buy and what processing does to it → how to
use it (one table, the pairings as a short list, one box) → the belief the dock repeats, checked, with
the look-alike and the remedy evidence → the namesakes → sources. The standard of 2026-08-26 (the
specimen case fold, the three voices, pairing cards, galley tiles, the varieties as cards) is retired
from the template; its CSS stays for older pages. Retired for good, as before: the promise box, the
Cook's Reason box, the Stories section, the Quick Reference card.

**Concision is a law, not a style.** Say it once. Clear, direct, efficient, without losing substance;
a repeated fact is a cut, not an emphasis.

## THE LEARNING CONTRACT (law)

Every article carries **at least three load-bearing facts a working professional chef — ten years
in — likely does not know.** Each one verified (Grade A/B for science; named record for history;
first-hand counted trial for at-sea claims). One of the three must land **in the first two
screens**; the template's pro-hook device (grid below) carries the loudest of them, wherever it sits.

- **The brigade test:** would a ten-year head chef stop mid-scan and reread? Run it on each of the
  three. If none passes, the piece is not ready — research deeper or kill the topic.
- **Vary the kind:** a number, a mechanism, a history — not three trivia of the same flavour.
- Mark the jolt: the surprising clause takes the `<mark>`, the source sits in the same beat.
- Fail honestly: if the subject genuinely holds fewer than three, narrow the subject (a sharper
  slice always holds more), don't pad the count.

## THE PIPELINE (phases and gates — run in order)

**0 · FIT.** State the rules summary; auto-select the template (never ask, never invent). No fit →
narrow, split, or refuse. Write the unique-angle sentence (gate 0a) and pick the one ownable move
(gate 0b) before drafting.

**1 · HUNT (research before a word is drafted).** Gather, in this order: the primary papers —
**resolve every DOI now, not at the end**; the tradition beat (named place, dated record, real
hands); the at-sea reality (holding °C, swell, provisioning); the money trail (who grows/lands/
funds/margins); and **six candidate Learning-Contract facts — keep the best three.** A draft
started before the hunt is finished will smuggle in filler.

**2 · BUILD.** Scaffold with `npm run new -- --template <name>`. Fill every mandatory beat of the
template and stay inside its word budget; open on the template's device; the template's own components
only, one box at most. (On a page built before 2026-12-28: a prose bridge between any two boxes, and
rotate devices vs the last 3–5 pieces, gate 0c.) Write the title and the lede last.

**3 · FINAL EDIT — a separate, adversarial pass. Never merged with drafting.**
The editor's job is to attack the draft, not admire it:
- **E1 Claims audit.** Extract every checkable claim → resolve → grade → verb matches grade →
  cut what can't reach B. (This is where fabricated citations die.)
- **E2 The cut.** Remove ~⅓. Every sentence pulls or dies. Canned template bridge lines shipped
  verbatim ("Before the numbers…") are filler — rewrite them piece-specific or cut.
- **E3 Spine test.** The device + the headings + the marked phrase + the one box alone must tell the
  whole argument.
- **E4 Stack scan.** One box at most; no paragraph over 130 words; nothing under a heading but its
  prose. (On a page built before 2026-12-28: no two boxes adjacent, ≤~150 words of unbroken prose,
  kickers under h2s.)
- **E5 Placeholder scan.** No `000`, no `[bracket]`, no `placeholder`, no `{{`, no empty box.
- **E6 Learning Contract.** The three facts present, marked, sourced; one in the first two screens.
- **E7 Identity check.** Signature object present; opening register honoured; forbidden moves
  absent; sameness audit vs the last 3–5 pieces passed.
- **E8 The 11 PM read.** The DNA test, as a tired chef, on a phone. The eye drifts once → not done.
  Then the authenticity read (DNA → *Authentic, and not AI*): a dash too many, a list of three for
  rhythm, a "not this, it is that", a heading that names its slot, a test nobody ran. Each one is a
  rewrite.

**4 · PROVE.** `npm run build` → `npm run validate` → `npm run lint` (0 errors). Then **render the
article headless and read the rendered page** — render contracts fail silently; the file being
right proves nothing. Blueprint: both galley-card PDFs exist and fit one A4.

**5 · SHIP.** `draft: true` always — every article passes the Studio gate; Arnaud is the only
publish authority. Push (push is the save). Corrections are printed, never quietly swapped.

## THE TEMPLATE IDENTITY GRID (the distinctiveness law)

Every template answers four questions differently: how it **opens**, what object **owns** it, where
the **pro learns**, and what it must **never** do. Two templates that answer alike are one template.

| # | Template | The promise | Opening register | Signature object | Pro-hook (Learning Contract lead) | Forbidden moves |
|---|---|---|---|---|---|---|
| 01 | Ingredient Profile | One ingredient: what to buy, how to keep it, how to use it, what the trade has wrong — the only ingredient template | **The specimen label**, then the order to give the supplier | `dl.specimen-tag` beside the pen sketch | **The blind spot** — what most pros have wrong about this everyday ingredient, with the paper that shows it | A sous-chef line; a fold around anything but the sources; pairing cards, tiles, a stat grid; a remedy claim the trials cannot carry; a history section; a recipe for a dish |
| 02 | Technique | One technique: the steps, each with its reason, then the proof (not a recipe) | **The sous-chef line, then the steps** | `ol.steps` with `steps__why`; the explainer when the mechanism visibly moves; one table of numbers | The threshold number on a primary paper, marked once | A step without its reason; recipe content (Recipe Blueprint's, 05); a second table; a failure story before the steps; a citation in brackets; certainty about a test nobody ran |
| 03 | Heritage | A dish's documented life, and what a chef may honestly tell a guest | **The definition**, then the dates | `ol.chronicle` + `p.legend` (the story struck through, then the record) | **Documented-vs-legend** — the origin story pros repeat, corrected against a named document | A sous-chef line; undated round-number history; an etymology with no dictionary behind it; a scene the record does not hold; quantities for the dish (05); a timeline graphic, cards, a ledger table |
| 04 | Study Decoded | One paper, read for what it shows and for what it cannot show | **The sous-chef line, then the library slip** | `div.slip` with its stamp, the rows "tested" and "not tested", and the checked line | The row "not tested" and the best evidence in people | A schedule, a dose or a number the paper did not test; a computed figure the paper does not print; a health claim the evidence cannot carry; a fourth heading; a second paper decoded; a citation in brackets |
| 05 | Recipe Blueprint | A recipe engineered: ratio, science, two services — **LOCKED, not rebuilt** | **The sensory payoff** — headnote sentence one, what the dish does when it works | The `rcp` engine + two galley cards + "Did you know" | The ratio (memorise once, rescale anything) + one measured number with DOI | Re-ordering ings/steps post-publish; baker's % outside the ratio box; touching the locked card design |
| 06 | Supply Alert & Forecast | An alert: one product, one dated number, one order, and what would prove the call wrong | **The ticket** — the price, the window, the order | `div.ticket` + the falsifier + "We report back: [date]" | The gap between the quoted commodity and the named product a galley buys, and what the moment does to the product itself | A sous-chef line; a call with no falsifier and no report-back date (don't ship); "certain"; urgency the number does not carry; a superlative with no source; a second product; more than three headings |
| 07 | Career & Industry | One question about the working life, answered with the published figures and the rule behind them | **The figures**, in the first sentence | `table.ledger`, the source on every row | The named rule to its paragraph, and the division that turns a monthly figure into an hourly one | A sous-chef line; a figure with no named source; one number where the sources give a range; an illustration presented as a real case; cards, racks, band ladders; legal or tax advice given as certain |
| 08 | Galley Operations | **One job in the galley**, as the list a chef works down | **The job in numbers**, then the list | `ul.ticks`, grouped by where you stand | The rulebook number behind a habit everyone half-knows, with the rule named | A sous-chef line; more than one job; a tick that cannot be done today; a count nobody counted; a station map unless the job is about space; a seven-section protocol |
| 09 | Port Call | The port, decoded from the berth — provisioning only | **The port's single hard fact** — the constraint that shapes every order | `table.chart` over the supplier **map** (Port Call's own kit) + the agent's order in writing | Who really holds the card, the auction or the cold chain, and the one number repeated at the pass | A sous-chef line; a venue detail not read on its own page; tourism prose; anything about eating out (Terroir's job); a rating; borrowing `terroir/_assets/guide/` |
| 10 | Equipment Review | Kit judged for a galley — **the verdict first** | **The sous-chef line, then the stamps** | `div.verdict` (BUY / SKIP, one stamped line per product) + `table.tested` | The maker's claim or the trade's rule checked against a named standard or a counted study | A softened verdict; a product with no model, price and date; someone else's test described as ours; an adjective where a unit belongs; **judging a field of two when the trade names ten**; picking one winner where two are genuinely level |
| 11 | Weekly Brief | The continuing conversation: the week, entered item by item | **The one action for the week** | `dl.log` + the last section, what closed and what is still open | One named source and one figure in every entry; the thresholds of the open calls | A sous-chef line; more than five entries; an entry with no dated source; a call with no settling date; a sign-off; a box |
| 12 | Essay | The plain page: an argument, a ranking explained, a question the trade keeps asking | **The answer**, stated flat | The absence of furniture: numbered markers and `p.pull`, one sentence set apart | One fact per section the reader did not have, with its named source | A sous-chef line; any box, card, tile, strip or table; a second sentence set apart; an accusation the sources do not carry; a quote without its date; an ending that repeats the opening |

**The call-back loop (founder law, 2026-08-24).** Every Supply Alert & Forecast ends with one
line — *We report back: [date]* — and the Weekly Brief's "Since last week" beat must settle every
call whose window or horizon has closed: held, missed, or falsified, printed plainly with the
number. A publication that keeps its own score is the one a professional trusts.

**The smart explainer (founder rule, 2026-08-24).** Techniques AND science mechanisms get an
interactive, animated explainer — *not always, but when it speaks*: when the mechanism has a visible
process (a set point, a phase change, an emulsion forming, a diffusion front). Bar = the egg
explainer (`_pencil-art/interactive/egg-explainer.html`): lit real-time 3D, self-explanatory from a
paused frame with the text hidden, reader-driven with a Play button, never autoplay, motion lock.
Where nothing moves, no animation — never decorate.

## Automation wiring

- `tools/draft.mjs` and `tools/rewrite.mjs` embed this file in every brief, after the DNA — the
  writing agent runs phases 1–3 itself; `--apply` then enforces phase 4's lint.
- The cloud routines (auto-draft, rewrite-queue, publish-and-post) obey phases 3–4 before any
  apply, and phase 5 always: `draft:true`, Arnaud gates live.
- `npm run lint` currently enforces: headline rules, emoji, banned words, unsourced phrasing,
  British spelling, the opening payoff device, `<mark>` presence, 150-word runs. On a page that links
  `notebook.css` (a rebuilt template): the notebook devices count as the opening, a paragraph over 130
  words replaces the 150-word rule, and it warns on more than two dashes, a claimed test, a second box,
  a citation in brackets, a colon in the title, and a sous-chef line outside 02, 04 and 10. The rest of the final edit
  (E1–E3, E5–E8) is judgment — run it as its own pass, never assume the linter caught it.
