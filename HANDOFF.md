# aldensworld v2 — handoff

This folder is the **v2 rebuild** of Alden's World — now **LIVE at https://aldensworld.github.io/** (as of 2026-12-23). v1 has been safely archived to `aldensworld/aldensworld-v1-archive` on GitHub and preserved as an immutable release (`v1-archive-2026-12-23`). The URL `aldensworld.github.io` now serves v2.

**⚠️ v2 is live but incomplete** — the landing's `# essays`, `# teaching`, `# about` nav items point to `#` placeholders. Public visitors clicking them land on the same page. Build those sections next, in priority order.

## Where things live

| Thing | Path | Notes |
|---|---|---|
| v2 working copy (iteration) | `ALDEN/08_site/aldensworld-v2/` (this folder — root files) | Own git repo. No remote yet. **Iterate on the root `index.html` and `style.css`.** |
| Landing (home) | `index.html` + `style.css` | Current v2 landing. |
| Lab section index | `lab/index.html` | Amjad-minimal findings list. Inherits `../style.css`. |
| Article template | `lab/queue-position/index.html` | First full findings paper. Locked article pattern for all future findings. |
| **Locked baseline (frozen)** | `baseline/` | Snapshot of the locked first-pass landing (commit `b44ffec`). **Do not edit.** Also tagged `baseline-locked` in git — `git checkout baseline-locked -- index.html style.css` restores the root to baseline if needed. |
| Legacy scratch | `_review/brand/` | Early brand-marks footer comparison (kept per earlier decision). Historical reference only — predates several design locks. |
| v1 site (archived) | `ALDEN/08_site/aldensworld.github.io/` (local clone) | **Archived 2026-12-23.** Remote renamed to `aldensworld/aldensworld-v1-archive`. GitHub release `v1-archive-2026-12-23` has an immutable zip snapshot. Do not push changes; v1 is read-only. Essays workflow has been dark since the rename. |
| Running project log | `ALDEN/alden-quant-finance-context.md` | Both v1 and v2 arcs are logged there. |
| v2 design context | `ALDEN/08_site/aldensworld-v2/alden-v2-site.md` | **Primary reference for v2 work.** Locked baseline spec + full decisions log + open threads. Read first. |

## Git state (restore points)

| Tag | Commit | What it is |
|---|---|---|
| `baseline-locked` | `b44ffec` | First-pass landing (narrow 600px, locked type system) |
| `landing-v2.1` | `baf73f5` | Landing + Netscape blue + hashtag prefix + footer |
| `landing-lab-v2.2` | `3293420` | Lab page + sitewide slash+split breadcrumb |

Current `HEAD` on `main` = `49ef3a9` (as of 2026-12-22 pause). Articles shipped since v2.2 tag: queue-position template + versioning.

## Borrowing from v1

Copy-by-hand only. No submodules, no symlinks. When you want something from v1 (a paragraph, an SVG, a CSS token, a workflow), copy the file or snippet in and adapt it. The point of v2 is a clean slate — importing structure wholesale defeats the exercise.

Good things in v1 that might be worth stealing:
- The order-book SVG (`aldensworld.github.io/lab/index.html` — the `<svg class="book">` block)
- The theme pill (`aldensworld.github.io/theme.js` + `.theme-pill` CSS in `style.css`)
- The daily Substack sync (`.github/workflows/essays.yml` + `scripts/fetch_essays.py`)
- The cache-bust discipline (`style.css?v=YYYY-MM-DD[letter]`)

v1's arc notes (Arc 1 and Arc 2 in the context document) record *why* each of those exists, so you can judge whether to carry the reasoning forward or start again.

## When v2 ships

Hosting decision was deferred — v2 is local-only until it's ready to publish. When it is, the live choices are:

1. **Project-pages site** at `aldensworld.github.io/<repo-name>/` under a new repo like `aldensworld/site-v2`. Simple, no DNS.
2. **New GitHub account** (e.g. `aldensworld2`) hosting it at `aldensworld2.github.io`. Clean root URL, two accounts to manage.
3. **Custom domain** (e.g. `kaysoliman.com`) pointed at the Pages deploy. Cleanest final URL, needs DNS.

If v2 is meant to *replace* v1 at `aldensworld.github.io` eventually: easiest path is (a) build v2 to a point where it's clearly better than v1, (b) rename v1's repo to free the `aldensworld.github.io` slot, (c) rename v2's repo to `aldensworld.github.io` to take it over. Pages deploy follows the repo name. No DNS needed. The redirect from v1's URL to v2's URL will be automatic if the repo name moves.

## Guardrails

- Never run `git` commands against v1 from this folder. The two repos are independent — `cd` matters.
- Any cross-cutting decisions (palette, theme toggle behaviour, copy voice) should be logged in a new Arc in `alden-quant-finance-context.md` (Arc 3+), not here. This HANDOFF.md is the "what / where" index; the Arcs doc is the running project log.
