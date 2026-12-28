# CLAUDE.md — Littoralicious

Operating guide for Claude Code in this repo. Littoralicious is a static, Firebase-hosted
yacht-chef food-science **publication** (https://www.littoralicious.com). Read this and
`content/DNA.md` before writing or changing anything.

## Before you start

1. Read **`content/DNA.md`** — mission (Nurture), the three pillars (Grandmother /
   Scientist / Yacht Chef), the DNA test, voice, banned words, sections, and the 12 templates.
2. **Match the design lock.** The look is sealed in `assets/css/style.css` (refined light
   journal; Georgia serif + system sans; paper `#fafafa`, ink `#0a0a0a`, sea `#2d4a5e`).
   Copy markup from the most recent equivalent file — never improvise the look.
3. **Never invent an article template.** Pick one of the 12 fixed templates (see DNA.md);
   fill the body only. Eleven were rebuilt on 2026-12-28, each around one device of its own; the
   Recipe Blueprint (05) is locked.
4. **Run the fact-check pass on every science claim.** Non-negotiable gate — DNA.md →
   *Source rule* → *The fact-check pass*, stated in full for readers in
   `articles/the-source-standard.html`. Grade A/B/C, cut anything below B, and run the eight
   tests. Test 1 is *resolve the DOI*: a citation that looks right and resolves to nothing is
   the most common way this publication has been wrong. Omit before you fabricate.
5. **Run `content/META-PROMPT.md` on every article** — the Master Meta-Prompt is the protocol
   that sequences all of the above: FIT → HUNT → BUILD → FINAL EDIT (gates E1–E8) → PROVE →
   SHIP. It carries two laws found nowhere else: the **Learning Contract** (three verified
   facts a ten-year professional chef doesn't know, one in the first two screens) and the
   **Template Identity Grid** (each template's opening register, signature object, pro-hook,
   forbidden moves). `draft.mjs` and `rewrite.mjs` embed it in every brief.

## Writing editorial — rules-first

**The first law (DNA.md): never lose focus.** Every line must pull the reader to the next —
that is the bar for publishing. Build focus in with the template's own parts: on Technique, Study
Decoded and Equipment Review the `.sous` line up top (the sentence you'd say to your sous chef, with
the whole piece as its argument; those three templates only, founder ruling 2026-09-08), then the
template's signature device, headings that say something, one box at most (the move), `.term` for
inline jargon, and no closing takeaway. Stay inside the word budget in the template file: short is the
rule, and a deeper piece is written only on a special topic Arnaud has named.

Before drafting any article/page, open the response with **two things**, in order:
1. A compact **rules summary** (~150 words): the first law (never lose focus), mission, the
   three pillars, the DNA test, source rule, banned words, design tokens, editorial firewall.
2. A **"Template fit:"** line — **auto-select** the matching template (never ask which);
   infer it from what the piece is and state it in one line (e.g. *"Template fit: Recipe Blueprint (05)"*). Then scaffold with `npm run new -- --template <name> …`.

Then write, and keep it **authentic, and not AI** (founder, 2026-12-28): true only, plain sentences,
two dashes at most, no list of three for rhythm, no "it is not this, it is that", never "I" or "tested
at sea" written for Arnaud. Build a **scannable spine** (the device + the headings + the marked phrase +
the one box alone tell the whole story); no paragraph over 130 words. See DNA.md → *Captivating design
— the notebook*. On a page built before 2026-12-28, keep the components it was built with. If the piece fits no
template, stop and propose narrowing or splitting — never invent a format. (Skip the summary only
on a tiny fix, or when Arnaud says to.)

**Template files.** All 12 template bodies exist in `templates/`, each named for its format
and used via `npm run new -- --template <name>`: `shore-larder` (01 Ingredient Profile),
`the-method-technique` (02 Technique — a counted test is its Bench slot; not a recipe),
`littoral-heritage-article` (03), `the-evidence` (04), `recipe-blueprint` (05 Recipe Blueprint = the
recipe), `signal-fire` (06 Supply Alert & Forecast — one template), `trade-winds` (07), `tight-ship`
(08), `port-call` (09), `the-locker` (10), `weekly-brief` (11), `essay` (12). The rebuilt ones link
`assets/css/notebook.css`, the stylesheet of their devices (new classes only; `style.css` is unchanged). Deleted 2026-09-01: the deep-dive,
the-horizon, the-lab. Shell helpers (not article types):
`standard.html` (generic fallback), `section.html` (section index pages), `og-image.html`.
Keep the masthead, footer, head-generation, and tokens identical across them; vary only the BODY.

## How publishing works (the whole job)

`data/articles.json` is the **single source of truth**. A zero-dependency Node build
regenerates everything else. You never hand-edit the homepage cards, section lists,
sitemap, RSS, or article `<head>` tags.

```bash
# 1. Scaffold (creates articles/<slug>.html + a draft entry in articles.json)
npm run new -- --slug <slug> --title "<title>" --category <cat> --subtag "<kind>" --template <name>

# 2. Write the body between BODY:BEGIN / BODY:END; fill date/tags/read_time/lede in articles.json
npm run preview            # build + local server at http://localhost:8080

# 3. Go live: remove "draft": true from the entry, then
npm run publish            # build → validate → firebase deploy
```

- `npm run build` regenerates: homepage card block (`HOMEPAGE-ARTICLES` markers),
  section pages (`CATEGORY-ARTICLES` markers), `sitemap.xml`, `feed.xml`, `data/draft-articles.json`.
- `npm run validate` blocks deploys on drift: a live article with no HTML, a broken
  internal link, a duplicate slug, a missing referenced asset. **If validate fails, nothing ships.**
- `draft: true` → appears only on the work-in-progress surface (robots-blocked), kept off
  the homepage / sitemap / feed. Remove the flag to publish. Drafts are a **flag, not a branch.**
- A new article's `<head>` (title, canonical, Open Graph, Twitter, JSON-LD Recipe/Article)
  is generated from its `articles.json` entry — don't hand-write it.

**Pipeline tools** (the automated draft → gate → live loop): `tools/draft.mjs` scaffolds an
article and writes a drafting brief (template structure + DNA + source) for an agent, then
`--apply` splices the written body and lints it. `tools/rewrite.mjs` is the annotate→rewrite
half: it bundles Studio review notes into a rewrite brief, `--apply` splices the new body and
re-lints. `tools/undraft.mjs` is the gated promotion to live — a draft is blocked while it has
lint errors or a queued rewrite (atomic: one blocked slug blocks the whole batch; `--force`
overrides loudly). `tools/review.mjs` deploys a draft to the Firebase preview channel and reads
back review notes. `npm run lint` is the editorial gate (emoji, banned words, headline rules,
the opening device, spine, British spelling; on a rebuilt template also paragraph length, dashes, a
claimed test, a second box, citations in brackets) — distinct from `npm run validate`, the structure gate.
CI (the live deploy Action) runs `npm run validate` and deploys `firestore.rules` before hosting.

## Repository map

```
data/articles.json     SINGLE SOURCE OF TRUTH (one entry per article)
articles/<slug>.html   article bodies (you write the BODY; head is generated)
tools/*.mjs            build · validate · lint · new · draft · rewrite · undraft · review · lib  (not deployed)
templates/*.html       fixed article + section templates  (DEPLOYED — the Studio reads them live)
content/DNA.md         editorial DNA  (not deployed)
assets/css/style.css   the sealed design system
assets/css/notebook.css  the notebook set: one device per rebuilt template (2026-12-28), new classes only
assets/js/             main.js (site behaviour) · community.js (Firestore comments) · firebase-config.js
index.html             homepage (generated card block)
<section>.html         shore-larder · the-method · littoral-heritage · the-evidence · the-bridge
sitemap.xml feed.xml   generated — never hand-edit
galleyorder/ menu/ game/   live tools on the site (see below) — NOT publication editorial
```

## Hosting & branch model

- **One hosting target: Firebase** (`firebase.json`, project `littoralicious-web-eceed`).
  Firestore backs the on-page comments (`community.js`). Deploy: `npm run publish`.
- **One branch is the truth and deploys: `main`.** No drafts branch, no parallel worktrees
  for published state. Use the `draft` flag for work in progress.
- `firebase.json` deploys the site but ignores build-time files (`tools/`, `scripts/`,
  `content/`, `*.md`). **`templates/` and `data/draft-articles.json` DO deploy** — the
  Studio reads both from the live site; don't add them to the ignore list.

## The tools stay on the site

`galleyorder/` (provisioning), `menu/` (menu builder), and `game/` (Sextant) are part of
littoralicious.com at their own paths and **deploy with the site** — do not remove them.
They are *not* publication editorial and don't appear in `articles.json`. (If git clones
get slow from their heavy data, move just the big files to git-lfs; URLs never change.)

## Hard rules (these override convenience)

- **Editorial firewall — TheWorldAffair is a SEPARATE publication.** It shares the host at
  `/theworldaffair/`. The only bridge: TWA's *gastronomie* domain may seed a Littoralicious
  article when genuinely useful to a yacht chef. No other TWA domain is a source, and
  Littoralicious content (Port Calls, Recipe Cards, Method articles) never enters a TWA edition.
- **Sextant (`/game/`) is not part of the publication** — it only rides the host. Never link
  or mix its identity editorially. (See NEXUS rule: Sextant ↔ Littoralicious separation.)
- **Never publish real names from WhatsApp / private chats.** Anonymise: "one chef," "a crew member."
- **No version numbers in active filenames.** No `style-v2.css`. Drafts use the `draft` flag.
- **Port Call carries a real supplier map** (founder ruling 2026-09-08, reversing the text-table
  rule). It uses Port Call's OWN kit at `terroir/_assets/port-call/` — never `terroir/_assets/guide/`.
  The separation that still stands is one of purpose, not pixels: **Port Call is a tool for work —
  suppliers, sourcing, stocking the galley; Terroir is a document for exploring a place.**
- **Don't hand-edit generated files** (homepage card block, section lists, sitemap.xml,
  feed.xml, draft-articles.json). Change `articles.json` + the body, then `npm run build`.

## Health checks

- `npm run validate` must be green before any deploy.
- After editing `articles.json` or any article, run `npm run build` so indexes/sitemap/feed stay in sync.
- Keep `data/articles.json` complete: every published piece has an entry; every entry has a file.
