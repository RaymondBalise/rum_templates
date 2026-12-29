---
name: rum-commit
description: >-
  Draft-only: write clean, structured git commit messages with a concise
  conventional header and 2-space indented bullets for human review, without
  ever staging, committing, or pushing files. Activate whenever the user asks
  for a commit message draft in this project.
---

# `{rUM}` Git Commit Message Skill (`rum-commit`)

Draft clear, structured git commit messages that capture both *what* changed
and *why*, strictly as copy-ready text for manual human execution.

---

## Hard Guardrails (Draft-Only / PHI Safety)

* **NEVER** run `git add`, `git stage`, `git commit`, `git push`, `git reset`,
  or any write/mutating git command.
* **NEVER** offer to stage, commit, or push changes on the user's behalf.
  Output the formatted commit message text only; the human is solely
  responsible for inspecting diffs for PHI or sensitive data and executing all
  git commands manually.
* **NEVER** run `git diff` on data directories (`data/`, `raw-data/`,
  `datasets/`) or data files (`.csv`, `.tsv`, `.rds`, `.rda`, `.parquet`,
  `.xlsx`, `.sqlite`). Inspect only read-only metadata (`git status -s`,
  `git diff --stat`, `git log --oneline -n 5`) and code or manuscript diffs.

---

## 1. Reconnaissance Before Drafting

1. Run `git status -s` and `git diff --stat` (plus `git diff` on code or
   manuscript files only, never data files) to inspect staged and unstaged
   changes.
2. Run `git log --oneline -n 5` to match recent commit scope conventions.
3. Output the formatted commit message directly in a fenced code block for the
   user to copy and run manually after reviewing their diff.

---

## 2. Commit Message Format

```text
type(scope): concise summary of what it solved
  - indented bullet explaining how or what changed
  - indented bullet explaining why the change was needed
  - reference to issue or source URL if applicable
```

### Allowed Types
* `feat`: New manuscript section, package function, data pipeline, or table
* `fix`: Bug fix, filtering correction, broken render fix, or `R CMD check` fix
* `docs`: `README.md`, `DECISIONS.md`, `CHANGELOG.md`, `NEWS.md`, or `roxygen2`
* `refactor`: Restructuring `R/` code or chunks without changing outputs
* `test`: Adding or updating `testthat` tests or verification checks
* `update`: Other project config, metadata, or styling (`.gitignore`,
  `.Rbuildignore`, `DESCRIPTION`, `.csl`, `.scss`) when other types do not fit

---

## 3. Formatting Rules

1. **Header Line (`<= 72` characters)**:
   * Keep the first line strictly at or under **72 characters**.
   * Use lowercase `type(scope): summary` with no trailing period.
2. **Indented Bullet Body**:
   * Use **2-space indented bullets** (`  - `) directly below the header line
     (2 to 5 bullets).
   * Never write free-form multi-paragraph commit bodies.
   * Explain **why** the change was made, not just filenames.
   * Write the header and bullets in plain English, avoiding unnecessary
     technical or code-specific jargon.
3. **Zero AI Attribution**:
   * Never add AI/LLM attribution, agent signatures, or `Co-Authored-By:`
     trailers.

---

## 4. Example

```text
feat(penguins): stratify bill dimension summary table by island
  - Clean species and island factor levels in R/clean_penguins.R
  - Add stratified gtsummary table (@tbl-morphology) to analysis.qmd
  - Account for island-level body size differences noted in exploratory plots
```
