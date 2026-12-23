# Alden v2 Site — Context

The running document for v2's design. Opens with the brief, grows as decisions land. Project-wide notes still go in `../../alden-quant-finance-context.md` (Arc 3).

Started: 2026-12-22.

---

## v2 is LIVE as of 2026-12-23

**https://aldensworld.github.io/ now serves v2.** v1 was archived to `aldensworld/aldensworld-v1-archive` on GitHub with release `v1-archive-2026-12-23` as an immutable snapshot. v1's daily Substack sync is dark until (and unless) it's ported to v2.

**⚠️ Known broken state:** the landing's `# essays`, `# teaching`, `# about` nav items go to `#` placeholders. Public visitors clicking them see no navigation. Fixing this is the top priority.

**What's on v2 today:**
- `/` landing — hero + intro + 4-row index + full footer
- `/lab/` section index — "Lab Findings:" bulleted list, 3 placeholder findings
- `/lab/queue-position/` article — full findings paper, locks the article template
- Shared `style.css`, no JS yet
- Frozen baseline in `baseline/` + git tag `baseline-locked`
- Site version in footer: **v2.0.0**
- Served locally on port 8766 (`cd` to this folder, `python3 -m http.server 8766`)

**Priority next steps (ordered by user impact):**
1. **Build `/essays/`, `/teaching/`, `/about/`** — these are currently broken for live visitors. Each inherits the lab pattern (800px, slash-split breadcrumb, intro + Amjad-minimal list). Bump to `v2.1.0`.
2. **Port the daily Substack sync** from v1 (`.github/workflows/essays.yml` + `scripts/fetch_essays.py`) and wire it into `/essays/`. Without this, the essays list goes stale.
3. **Add real lab findings** (content for `queue-position`, plus `venue-rejection`, `candle-bias`, more). Bump patch per finding.
4. **Purchase `aldens.world` domain** if still the plan (breadcrumb label currently assumes this). If sticking with `aldensworld.github.io` permanently, decide whether to keep `aldens.world` as a brand label or change the breadcrumb.
5. **Dark mode** — `@media (prefers-color-scheme: dark)` palette flip. Low priority.
6. **Clean up `_review/brand/`** — scratch scratchpad pushed to public repo. Delete if you don't need the historical reference.

**Design guardrails already locked (don't re-litigate without reason):**
- Fonts: Source Serif 4 (H1 only) + IBM Plex Sans (body) + IBM Plex Mono (breadcrumb, meta)
- Palette: warm paper `#fafaf7`, ink `#1a1a1a`, mute `#6f6f6f`, Netscape link `#0000EE`
- Landing column: 600px; section pages + articles: 800px
- Breadcrumb: slash `/` separator, two-line max (root on line 1, rest inline on line 2), every segment Netscape blue
- Home-index row prefix: `#`
- Footer: disclaimer + vertical text-only social links (no icons) + `Last updated YYYY-MM-DD` (ink) `vX.Y.Z` (mute) shade-contrast metadata
- Article dateline: `.date` muted + `.src` ink (publication-primary, research-publication grammar)
- Takeaway callout: Netscape-blue left border, uppercase label, short block

All reasoning in the Decisions log below.

---

---

## The brief (Alden's words)

> Site v2 is going to be minimal and super clean. A blend between traditional and modernity.
>
> I always picture these minimal pages. Retro looking. Like as if you are navigating an old internet or intranet site where the breadcrumbs are your navigation.

## Reading of the brief

Three directions braided together:
1. **Minimal / clean** — information-dense but uncluttered; typography carries the design, not graphics or chrome.
2. **Retro / old-internet** — pre-social-media web aesthetic: serifs or monospace, left-aligned columns, visible structure, dates that matter, no hero images, no gradients.
3. **Breadcrumbs as navigation** — the URL/path is the primary wayfinding device. No persistent top nav, or a very muted one.

The "blend of traditional and modernity" is the hinge: the structure and rhythm are old-web, but the type choices, spacing, and small details should feel contemporary — not kitsch.

## Reference frame (for calibration)

Sites that live in this neighbourhood, each with a different mix:
- Jakob Nielsen's useit.com — pure old-web, little modern polish
- Craigslist — retro by refusing to redesign; functional
- Edward Tufte's pages — considered serif typography on a plain structure
- Berkshire Hathaway — extreme reductionism; links in default blue
- Hacker News — utilitarian; modern enough despite the dated look
- Werner Herzog's werner-herzog.com — single column, minimal CSS, strong voice
- Apache's directory listings — the breadcrumb/file-tree native idiom
- Gwern.net — modern typographic polish on a dense, text-first page

Not all of these are candidates to copy; they're a vocabulary for discussion.

## Open questions

Not answered yet. Each would change the design meaningfully:

1. **Reader or wayfinder?** When someone lands, should they read something (Alden's pitch, a current note), or go straight to a directory and pick where to go?
2. **Content width.** The Desk uses 650px. Old-web is often less (500–600px) or more (unconstrained text wrap). v1 constraint was 1100px — does v2 inherit that, or is this a chance to go narrow?
3. **Type direction.** Serif (classic literary — Georgia, Charter, EB Garamond), monospace (hacker intranet — IBM Plex Mono, JetBrains Mono, system `monospace`), or a serif/sans split? This is the single biggest aesthetic lever.
4. **Colour.** Default-browser link blue (`#0000EE` / `#551A8B` visited) is the most retro move. A single quiet accent. Pure monochrome. Something else.
5. **Breadcrumb grammar.** `alden.world › lab › notes` (angle quote), `alden.world / lab / notes` (slashes, URL-like), `Home > Lab > Notes` (capitalised, text), or literal `~/lab/notes` (tilde-home filesystem).
6. **Dates.** Every page shows a "last modified" line? Only notes? Not at all?
7. **The index.** Listed as a directory (name/size/date/description columns), as a short bulleted list, or as prose with inline links?

Mockups below pick positions on these to make the choices concrete.

---

## Decisions log

| Date | Decision | Why |
|---|---|---|
| 2026-12-22 | Context lives here (`alden-v2-site.md`) in the v2 folder; project-wide notes stay in the Arcs doc. | HANDOFF.md convention: "what/where" index per folder, Arcs doc for project log. |
| 2026-12-22 | Overall direction: Variant B — "modernized retro" — breadcrumb-nav as the primary wayfinder, 600px narrow column, pure monochrome, no persistent top-nav. | Of the three mockup lanes (pure old-intranet monospace, modernized retro, personal-letter), B carried the "blend of traditional and modernity" from the brief without going kitsch and without giving up the clarity needed for long-form prose. |
| 2026-12-22 | **Type system locked.** Three-way blend: **Source Serif 4** on the H1 only; **IBM Plex Sans** for body, intro, index titles, descriptions, subtitle; **IBM Plex Mono** for the breadcrumb and the footer meta line. | Serif title asserts a literary note that makes "Alden's World" feel like a publication, not a dashboard. Plex Sans carries long-form prose without strain (research notes, essays will land there). Plex Mono on breadcrumb + meta plants the "dev / URL-grammar" flag — the retro-dev signal the brief asked for lives there, not in the body. |
| 2026-12-22 | Ruled out: Opt 2 full-monospace (JetBrains Mono / Plex Mono throughout). | Kay writes at length — Substack essays, research notes. Monospace prose fatigues the eye past a few hundred words. Full-mono signals "hacker site" when the audience is traders/recruiters/essay readers who read "modern technical publication" more fluently. |
| 2026-12-22 | Ruled out: Variant A (pure directory-listing) and Variant C (dateline/letter format). | A lost personality; C was narrower than the content mix will fit as the site grows (long essays, research archive). B scales. |
| 2026-12-22 | Index titles (`lab`, `essays`, `teaching`, `about`) stay in **IBM Plex Sans**, not Source Serif 4. | Four reasons: (1) H1 earns its distinctiveness as the only serif on the page; making index titles serif flattens the hierarchy. (2) Lowercase single-word items read as URL-path segments, which is a web/dev convention that wants sans or mono, not serif. (3) Consistency across pages: the same word (e.g. "lab") already appears in Plex Mono in the breadcrumb and Source Serif 4 in the lab page H1; adding a third font for it in the home index would be noise. (4) Keeps the three-font grammar clean — Source Serif 4 for THE title of a page (H1 only), Plex Sans for content and labels, Plex Mono for coordinates/URLs. The TOC-in-serif book metaphor was the strongest counter-argument but costs the cleaner web grammar. |
| 2026-12-22 | Baseline frozen into `baseline/` subfolder and tagged `baseline-locked` in git. Iteration continues on the root files. | Explicit mental model: root is where work happens, `baseline/` is the reference to go back to. Doubly safe (folder copy + git tag) so an accidental edit to the root never loses the locked design. Served side-by-side (`/` and `/baseline/`) for quick visual A/B. |
| 2026-12-22 | Added a footer disclaimer line above the dateline: *"Alden's World is the home of Kay Soliman's work. Education and research, not investment advice."* | Legal + identity note, Plex Sans 13px muted so it reads as content rather than metadata. Placed above the Plex Mono dateline since it's semantically more prominent (identity/legal > page-metadata). |
| 2026-12-22 | Added vertical footer links list (linkedin / github / substack / email), short labels in Plex Mono muted. | External pointers for "find me elsewhere". Vertical list chosen over horizontal because it reads as a personal "contacts" section rather than a generic social bar — aligns with the retro/intranet brief. Labels shortened from full URLs to service names because URLs felt heavy against the short-label rhythm. |
| 2026-12-22 | **Site-wide link colour locked at Netscape `#0000EE`** (hover `#0000AA`). Applied to all `<a>` elements: breadcrumb, index titles, footer links. | Full spectrum compared in `_blue/` variants (GitHub `#0969da`, deep navy `#1a365d`, deepest `#003366`, Google `#1a0dab`, true-blue `#0033CC`, bright `#0066CC`, Netscape `#0000EE`). Kay picked Netscape. Reads max-retro — the oldest hyperlink blue in computing history. Note: this leans harder into "retro dev personality" than "institutional navy" — a conscious positioning choice to make the dev-personality signal the dominant one. The institutional note in the brief comes through in the typography and layout restraint rather than in the accent colour. |
| 2026-12-22 | `_blue/` comparison variants deleted after the pick was made. | Keep the folder tidy; the git history preserves them. |
| 2026-12-22 | **Footer link icons: none.** Links stay as short Plex Mono text (`linkedin / github / substack / email`), vertical list, Netscape blue, no visual prefix. | Six icon variants compared (pixel SVG, brand marks, ASCII brackets, unicode glyphs, tilde paths, em-dash prefix). Kay picked text-only. Reasoning: the max-retro Netscape blue is already carrying the "vintage dev" signal — adding modern brand marks creates mixed signals, and adding pixel/retro icons doubles-down to the point of kitsch. Text-only matches the restraint of the institutional half of the brief and the confidence of the dev half. In the djb.net / Dan Luu / academic-page tradition: the type and the blue do everything; decoration without function is cost. |
| 2026-12-22 | `_icons/` comparison variants deleted after the pick was made. | Same rationale as `_blue/`: git history preserves them. |
| 2026-12-22 | Home-index row prefix switched from em-dash to **`#` (hashtag)**. Grid tightened: col 1 `1em`, column-gap `6px`, description column gets `margin-left: 16px` to preserve breathing room on the other side. | The em-dash was editorial-classical; the hashtag reinforces the dev-native anchor grammar already used by the breadcrumb (URL fragments, Markdown headings, Git refs). Netscape blue links + hashtag prefix = everything on the page speaks URL/markdown. Spacing tightened because `#` is visually lighter than em-dash and needed to sit closer to each title to read as a semantic prefix rather than a floating marker. |
| 2026-12-22 | Breadcrumb label changed from `alden.world` to **`aldens.world`** to match the planned domain. | The published v2 site is intended to live at `aldens.world` (apostrophe dropped, dot-separated). The breadcrumb should read the real URL rather than a working placeholder. |
| 2026-12-22 | Subtitle changed from *"A personal site."* to **_"Trading, risk and the systems behind them."_** | "A personal site" was correct but generic; the new tagline positions the site immediately. Echoes v1's hero ("Order books, risk and the systems that run them") with tightened phrasing. Signals the quant-finance content on landing, consistent with the brief's "investment/institutional + dev" positioning. Italic styling retained from `.sub`. |
| 2026-12-22 | **First sub-page built: `/lab/index.html`.** Section pages use `<main class="section">` with `max-width: 800px` (33% wider than landing's 600px). | Landing is a pitch page benefiting from narrow gravity; section pages carry lists, scannable overviews, and future prose, so they get breathing room. 800px picked as a consistent sub-page width for lab/essays/teaching/about. |
| 2026-12-22 | **Breadcrumb current-page segment colour changed from muted to Netscape blue.** Every segment (`aldens.world`, `lab`) now the same blue. | Earlier convention: current page = muted "you-are-here" marker. User asked why `lab` wasn't blue like `aldens.world`. Changed to full URL-path consistency — every segment reads as a URL hop, dev-grammar coherent. Current-page segment is still a `<span>`, not a link (clicking does nothing), but visually matches. |
| 2026-12-22 | **Lab notes list → Amjad-minimal.** Dropped the `# slug / date / headline / description` row structure. Replaced with: `<p class="list-label">Lab Findings:</p>` + plain `<ul>` of title-only links. Default disc bullets, muted marker, blue link text, underline-on-hover. | Inspired by Amjad Masad's blog essays list (reference screenshot). Signals "old personal web / academic page" tradition (djb, Dan Luu, Kevin Kelly). Dropped slugs because they repeated the identity in two forms. Dropped dates and descriptions because the user went all-in on the minimal. If scanning becomes hard once there are 10+ findings, dates come back. |
| 2026-12-22 | Section label "Notes" → **"Lab Findings:"**. | More specific, aligns with how Kay describes the content ("findings" and "documented studies" from his quant work). Trailing colon mirrors Amjad's "Essays:" pattern. |
| 2026-12-22 | **Article page width convention: 800px** (same as lab index). | Articles will be research-flavoured with numbers and potential tables; 800px matches. Visual continuity with the section-index. Trade-off: prose lines are slightly longer than the 60-75 character optimum. Figures/tables can use the full width. If reading feels too wide once a real article exists, we can add a narrower prose container inside. |
| 2026-12-22 | **Breadcrumb separator: `/` (slash), not `›` (chevron). Layout: two-line maximum — root on line 1, everything below root inline on line 2 (indented 1.6em).** Sitewide. | Slash is the native URL/filesystem separator, matching the breadcrumb's Plex Mono / URL-grammar signal (hashtag prefixes, Netscape blue). Chevron is editorial/web-nav land. Two-line-max keeps the breadcrumb compact regardless of path depth: `aldens.world /` always sits alone as the first line (the root), then "section / article / anything-deeper" flows inline on line 2. Avoids a stair-step that would grow vertically with every level. On landing: 1 line (just root). On section pages: 2 lines (root, section). On articles: 2 lines (root, section + article inline). Implementation: HTML wraps segments 2+ in a single `<div>` under `.crumb`, which the existing `.crumb > div + div { margin-left: 1.6em }` CSS indents. |
| 2026-12-22 | **Article page pattern (locked via `/lab/queue-position/` dummy build).** Structure: breadcrumb → `<hr class="rule">` → `<header>` with H1 + `.meta-line` dateline → `<article class="finding">` containing lede paragraph, H2 sub-sections, `<aside class="takeaway">` callout → `<hr class="rule">` → shared footer. Max-width 42em on `.finding` (prose column ~670px, narrower than the 800px `main.section` for reading comfort while keeping meta/header at full width). | Writing-first layout borrowed from v1's case-notes structure but rebuilt in v2's palette. Takeaway block uses Netscape-blue left border (the only accent on the site), with a small uppercase label in Plex Sans. H2 section heads in Plex Sans 600/20px — reserves Source Serif 4 for the H1 page title anchor. Inline `.label` spans in Plex Mono muted for things like `(paper)`, `(live)`, `(tick backtest)` — reads as data-source tags without pulling the eye-line. |
| 2026-12-22 | **Article `.meta-line` dateline format and treatment.** Format: `YYYY-MM-DD <gap> <publication name>`. Plex Mono, 16px. Colour contrast separates the two parts instead of a visible separator character: **`.date` in `--mute`, `.src` in `--ink`** (publication name as the primary anchor). 1.4em gap between them. No pipe, no bullet, no comma. | Tried `|` pipe first — read as data-table. Tried color contrast with date primary — reads as blog-post convention. Flipped to source-primary — reads as research-publication convention. For Kay's positioning (building Benchmark Trading Labs as a research brand, audience is recruiters/quants who scan for institutional credibility, differentiation from Desk & Code Labs blog posts), source-primary is the stronger read. Every finding page reinforces the lab's identity as a publishing institution. If positioning ever softens, flip back to date-primary. |
| 2026-12-22 | **`.label` inline data tags** in Plex Mono 13px muted, e.g. `(paper)`, `(live)`, `(tick backtest, confirmed live)`. | Research notes carry data-source tags inline; mono + muted keeps them visible but recessive, like a monospace footnote. Lifted from v1's convention. |
| 2026-12-22 | **Site versioning: semver `vMAJOR.MINOR.PATCH`, shown in every page footer inline with "Last updated".** Current: **`v2.0.0`**. Separator is color-contrast only (no visible `·`/`\|`/comma): "Last updated YYYY-MM-DD" in `--ink`, version in `--mute`, 1.4em gap. | Dev-aesthetic touch that compounds solid feel. Semver is the universal convention. **Bump rules:** MAJOR when the site has a visible overall redesign; MINOR when a new section/feature ships; PATCH for tweaks, typo fixes, copy edits. Updated by hand in each page footer (same workflow as cache-bust). When v2 goes live at `aldens.world`, number stays `v2.0.0` (no pre-release tag). **Why "Last updated" is primary and version is secondary:** "Last updated" is useful information readers actually want (recency of content); version is cool aesthetic that works best when quiet (classic quiet-dev-touches principle — like vim/tmux showing version subtly in a status bar). Note: this differs from the article `.meta-line` dateline (`.src` primary over `.date`), where the brand name is the anchor because it's identity-establishing. Different context, different hierarchy. |

---

## Locked baseline (2026-12-22)

### Type system
- **H1 ("Alden's World"):** Source Serif 4, 40px, weight 600, letter-spacing −0.01em, line-height 1.1
- **Body + intro + index titles/descriptions + subtitle:** IBM Plex Sans, 16px base, line-height 1.55
- **Breadcrumb + footer meta:** IBM Plex Mono, 13px (crumb) / 12px (meta), colour `--mute`

### Palette
- `--bg`: `#fafaf7` (warm off-white paper)
- `--ink`: `#1a1a1a` (near-black, not pure black — softer in daylight)
- `--mute`: `#6f6f6f`
- `--line`: `#00000014` (~8% black alpha, matches the v1 Desk-inspired overlay pattern)
- No accent colour. Pure monochrome.

### Layout
- Single centered column, `max-width: 600px`
- Padding: `72px 24px 96px` on `<main>`
- Thin faint rule between breadcrumb and header, and between content and footer meta

### Nav pattern
- No persistent top nav. **The breadcrumb IS the nav.** On the home page: `alden.world ›` (trailing arrow, nothing after — indicates "you're here"). On a deeper page: `alden.world › lab ›` with every prior segment clickable. This is the whole wayfinding story.

### Interactions
- Link hover: opacity 0.9 → 1 on index rows; `--mute` → `--ink` on breadcrumb
- Underline appears on `.idx .t` on hover (dev-doc convention)
- Reduced motion honoured

### Structural conventions
- Page title on `<h1>`; one-line italic subtitle in `.sub`; short prose intro in `.intro`; index in `.idx`
- Footer meta is a single dateline — `Last updated YYYY-MM-DD`

### Dependencies
- Google Fonts: IBM Plex Sans (400, 500, 600, italic 400), IBM Plex Mono (400, 500), Source Serif 4 (opsz 8–60, wght 500–700)
- No JS yet. Pure HTML/CSS.

---

## Action items (TODO outside code)

- **Purchase the domain `aldens.world`.** The breadcrumb on v2 reads `aldens.world ›` and the context assumes this will be the live URL. Until the domain is secured, it's an aspirational label. Check availability and buy when confirmed. If `aldens.world` isn't available, the breadcrumb label and the planned hosting path both need re-decisions.

## Open threads

- **Section pages: `/lab/` done** (first sub-page shipped 2026-12-22). **`/essays/`, `/teaching/`, `/about/` still to build** — each will inherit: `<main class="section">` at 800px, breadcrumb pattern (`aldens.world › <section> ›`, both blue), Source Serif 4 H1, Plex Sans intro prose, Amjad-minimal list style for section lists, footer carried from landing.
- **Article pages (`/lab/<slug>/`)** — not built yet. Convention locked: 800px width. First article will reveal if prose at 800px reads too wide; if so, add a narrower `.prose` container inside.
- **Lab findings links are placeholders** (`href="#"`). When articles are built, swap each `href` to the actual slug path (e.g. `queue-position/`).
- **Dark mode** — not implemented on v2. v1's theme pill is available to port but may not fit the retro aesthetic as cleanly. Decide when there's content to look at in both themes.
- **Essay archive pattern** — once the first essay/note is drafted, decide the archive layout (directory-listing style vs. dated list vs. prose index). Lab already has a pattern on v1 worth studying.
- **Prefers-color-scheme** — the current palette is light-only. Adding a `@media (prefers-color-scheme: dark)` block that flips `--bg/--ink/--mute/--line` would respect OS without a toggle. Low effort; defer until section pages exist.
- **Footer** — currently just a dateline. No links yet. v1 has LinkedIn / GitHub / Substack in the footer; whether v2 wants the same is open.
- **Breadcrumb grammar on deeper pages** — the convention is `alden.world › lab ›` but the final segment on the current page could be either rendered as plain text (not a link) or as a clickable "you are here" link. Decide when the first section page ships.
- **`.gitignore`, `LICENSE`, `README.md`** — not added yet. Add when the site shape is clearer and ready for a commit.
