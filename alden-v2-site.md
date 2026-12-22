# Alden v2 Site — Context

The running document for v2's design. Opens with the brief, grows as decisions land. Project-wide notes still go in `../../alden-quant-finance-context.md` (Arc 3).

Started: 2026-12-22.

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

## Open threads

- **Section pages (`/lab/`, `/essays/`, `/teaching/`, `/about/`)** — not built yet. Landing was the first canvas; sections inherit the type system when started. Each page should use the breadcrumb as nav (`alden.world › lab ›`) and the same `.wrap`-equivalent 600px column.
- **Dark mode** — not implemented on v2. v1's theme pill is available to port but may not fit the retro aesthetic as cleanly. Decide when there's content to look at in both themes.
- **Essay archive pattern** — once the first essay/note is drafted, decide the archive layout (directory-listing style vs. dated list vs. prose index). Lab already has a pattern on v1 worth studying.
- **Prefers-color-scheme** — the current palette is light-only. Adding a `@media (prefers-color-scheme: dark)` block that flips `--bg/--ink/--mute/--line` would respect OS without a toggle. Low effort; defer until section pages exist.
- **Footer** — currently just a dateline. No links yet. v1 has LinkedIn / GitHub / Substack in the footer; whether v2 wants the same is open.
- **Breadcrumb grammar on deeper pages** — the convention is `alden.world › lab ›` but the final segment on the current page could be either rendered as plain text (not a link) or as a clickable "you are here" link. Decide when the first section page ships.
- **`.gitignore`, `LICENSE`, `README.md`** — not added yet. Add when the site shape is clearer and ready for a commit.
