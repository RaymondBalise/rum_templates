# Project Decision Log

This document records technical and architectural decisions made throughout the
lifecycle of `rum_templates`.

Entries are ordered chronologically with newest entries at the top.

---

## 2026-12-29: Plain-Language Agent Rules, Function Standards & PHI Safeguards

- **Context / Problem**: Real-world testing of `{rUM}` agent skills surfaced
  four friction points: developer jargon (`high-signal`, `magic numbers`,
  `boilerplate`) in skill prose; missing guardrails on when agents should
  extract functions and document them; `rum-workflow-project` calling
  `rUM::write_quarto()` even when converting an existing R script, risking a
  stale RStudio/Positron editor buffer overwriting the populated `.qmd`; and
  the need to remind users working with PHI or sensitive data about cloud-based
  AI coding assistants without hardcoding a single IDE tool or nagging on every
  session.
- **Decision Taken**:
  1. **Plain-Language & Jargon Removal**: Reworded `rum-devlog` and
     `rum-workflow-project` to remove developer jargon and added an explicit
     plain-English communication rule across `AGENTS_project.md`,
     `AGENTS_package.md`, `rum-devlog`, and `rum-commit`.
  2. **Function Extraction & `roxygen2` Standard**: Added the Rule of Three
     (create a new function only when a task is repeated 3+ times, unless
     explicitly requested) and required a `roxygen2` skeleton (`#'` title,
     `@param`, `@return`; `@noRd` for internal package helpers) on every new
     function in `AGENTS_project.md`, `AGENTS_package.md`, and `rum-devlog`.
  3. **Direct `.qmd` Authoring from Existing Code**: Split
     `rum-workflow-project` Section 1 so `rUM::write_quarto()` is used for
     blank starter templates, while existing code is written into a complete
     `.qmd` in one step and verified to render.
  4. **Paired PHI Safeguards (`rum_templates` + `{rUM}`)**: Extended the
     Privacy Gate in `AGENTS_project.md` and `AGENTS_package.md` so active
     agents remind users who mention PHI or sensitive participant data to
     verify AI tool compliance or disable cloud-based AI assistants. Added an
     explicit trigger and draft-only stop (`never run git add, git commit, or
     git push`) on the `rum-commit` entry in both `AGENTS_*.md` files so any
     mention of committing, staging, or pushing loads `rum-commit` even without
     a slash command. Paired this with a one-time, tool-agnostic
     `usethis::ui_info()` notice in `{rUM}`'s `make_project()` and
     `make_package()` (avoiding a noisy `library(rUM)` startup banner). Kept
     `template-version: 1` unchanged in `.qmd`/`.Rmd` templates.
- **Rationale & Trade-offs**: Pairing a one-time scaffold notice in `{rUM}`
  with a conditional agent-side reminder in `AGENTS_*.md` protects regulated
  workflows without nagging non-clinical users or naming only one IDE tool.
  Repeating the plain-language rule in `rum-devlog` and `rum-commit` trades a
  small amount of duplication for reliable compliance across different AI tools.
- **Related Files**: `supporting/agents/AGENTS_project.md`,
  `supporting/agents/AGENTS_package.md`,
  `supporting/agents/skills/rum-devlog/SKILL.md`,
  `supporting/agents/skills/rum-commit/SKILL.md`,
  `supporting/agents/skills/rum-workflow-project/SKILL.md`, `CHANGELOG.md`
  (companion `{rUM}` edits in `R/make_project.R` and `R/make_package.R`)

---

## 2026-12-11: Enforce Strict Draft-Only & PHI-Safe Guardrails in `rum-commit`

- **Context / Problem**: During `{rUM}` PR review for covered-entity clinical
  research workflows, the original `rum-commit` skill language ("whenever
  committing changes" and "when offering to commit") implied an AI agent could
  execute `git add`, `git commit`, or `git push` on approval, and its
  unrestricted `git diff` instruction risked pulling raw data or PHI-adjacent
  tables into model context.
- **Decision Taken**: Hardened `supporting/agents/skills/rum-commit/SKILL.md`
  with an explicit top-of-file **Hard Guardrails (Draft-Only / PHI Safety)**
  section containing three `NEVER` rules: (1) never run `git add`, `git stage`,
  `git commit`, `git push`, `git reset`, or any mutating git command; (2) never
  offer to commit or push on the user's behalf, outputting copy-ready message
  text in a fenced block only; and (3) never run `git diff` on data directories
  (`data/`, `raw-data/`, `datasets/`) or data files (`.csv`, `.tsv`, `.rds`,
  `.rda`, `.parquet`, `.xlsx`, `.sqlite`). Kept `template-version: 1` unchanged
  in `.qmd`/`.Rmd` templates since only supporting agent tooling changed.
- **Rationale & Trade-offs**: Guarantees human-in-the-loop PHI inspection
  before anything leaves a covered entity while preserving structured commit
  message drafting across Posit Assistant, Claude Code, and Antigravity. Trade-
  off is requiring the user to copy and run the git commit manually, which is
  the intended safety boundary.
- **Related Files**: `supporting/agents/skills/rum-commit/SKILL.md`,
  `CHANGELOG.md`

---

## 2026-11-12: v1 Template Architecture, Bundled Assets, and Agent Tooling

- **Context / Problem**: Externalizing `{rUM}` (`v2.4.0+`) templates into a
  standalone repository exposed several maintenance and runtime issues:
  `knitr` option drift across 14 `.qmd`/`.Rmd` templates, conflicting coding
  conventions between standalone projects and R packages, live network fetches
  to `zotero.org` and `RaymondBalise/rUM` during scaffolding, root-level `.bib`
  and `.csl` clutter, and installed-only `system.file()` lookup errors during
  active package vignette development.
- **Decision Taken**:
  1. **Scaffold-Time Partial Injection**: Extract shared `knitr` chunks to
     `supporting/partials/` (`knitr_analysis.yml`, `knitr_slides.yml`,
     `knitr_rmd.Rmd`) and splice `{{knitr_opts}}` via manifest `inject:` maps,
     stamping templates with `template-version: 1` while `{rUM}` fetches live
     `main.zip` archives.
  2. **Split Project vs. Package Agent Rules & Root Dogfooding**: Map
     `AGENTS_project.md` and `AGENTS_package.md` (plus `rum-workflow-*`) to
     `AGENTS.md` and `.agents/skills/rum-workflow/SKILL.md` via `project.yml`
     and `package.yml`, replacing `dated_progress_notes.md` with `rum-devlog`
     (`DECISIONS.md` + `CHANGELOG.md` / `NEWS.md`) and `rum-commit`. Track a
     matching root `AGENTS.md` with lightweight `CLAUDE.md` and `GEMINI.md`
     wrappers in `rum_templates` itself.
  3. **Bundled Citation & Slide Assets**: Vendor `apa.csl` (new default),
     `mla.csl`, and `the-new-england-journal-of-medicine.csl` into `bib/`
     (`vignettes/bib/` for packages), and bundle `clean_title_page.html`,
     R/Medicine `styling/img/` artwork, and `quarto_slides_example.qmd` in
     `manifests/slides.yml`.
  4. **Package Data & Script Scaffolding**: Scaffold `inst/extdata/`,
     `inst/scripts/{libraries,do_everything}.R`, `vignettes/.gitignore`,
     guarded `library(arrow)` (`requireNamespace()`), and an
     `inst/extdata/`-scoped `read_extdata()` helper across package vignette
     templates (omitting pre-created `data/` in `package.yml` so non-`.rda`
     files are not placed in `data/`, while `usethis::use_data()` creates
     `data/` on demand).
  5. **Classroom Ergonomics & Agent Adaptability**: Keep `error: true`,
     `analysis` dataset naming, and `{r label}` chunk headers intact for
     teaching workflows; adapt `AGENTS_*.md` and `rum-workflow` to match the
     existing chunk style in `.qmd` files and inspect render stderr for chunk
     errors; preserve existing `@R-*` package citations across multi-document
     `bib/packages.bib` renders; and guard `libraries.R` auto-installation
     with `interactive()` and a CRAN mirror fallback.
- **Rationale & Trade-offs**: Consolidates every scaffolded template and binary
  asset into a single versioned download (`rum_templates` `main.zip`), keeps
  delivered `.qmd`/`.Rmd` files self-contained with teaching comments intact,
  prevents contradictory AI rules, and supports `devtools` workflows before
  package installation. Raw templates in this repo require `{rUM}` scaffolding
  before rendering.
- **Related Files**: `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `manifests/*.yml`,
  `analysis/*`, `slides/*`, `styling/**`, `supporting/**`
