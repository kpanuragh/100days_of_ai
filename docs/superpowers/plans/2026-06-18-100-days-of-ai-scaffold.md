# 100 Days of AI — Scaffold & Phase 0 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Create the repo scaffold (README progress tracker, journal, folder skeleton) and a detailed day-by-day breakdown for Phase 0 (days 1–10) so the learner can start immediately.

**Architecture:** This is a content/curriculum build, not a code feature. Each task produces markdown and folder structure. "Verification" steps are concrete checks (file exists, checklist has the right count) rather than unit tests. Later phases (1–5) are detailed just-in-time, not in this plan.

**Tech Stack:** Markdown, git. (The curriculum itself uses Python/Colab, but this scaffold task only produces docs and folders.)

## Global Constraints

- Learner: knows basic Python, new to ML, ~30 min/day, project-first, goal = understand fundamentals.
- Tone: encouraging, beginner-friendly, no unexplained jargon.
- Every day must be doable in ~30 min and produce a committed file.
- Git identity: name "Anuragh K P", email "kpanuragh@gmail.com".
- Spec reference: `docs/superpowers/specs/2026-06-18-100-days-of-ai-design.md`.

---

### Task 1: Folder skeleton + journal

**Files:**
- Create: `phase-0-setup/.gitkeep` through `phase-5-modern-ai/.gitkeep` (6 phase folders)
- Create: `journal.md`

- [ ] **Step 1:** Create the six phase folders, each with a `.gitkeep`:
  `phase-0-setup/`, `phase-1-core-ml/`, `phase-2-classic-algorithms/`, `phase-3-neural-nets/`, `phase-4-deep-learning/`, `phase-5-modern-ai/`
- [ ] **Step 2:** Create `journal.md` with a heading and one example entry template.
- [ ] **Step 3 (verify):** `ls` shows all six folders; `journal.md` exists.
- [ ] **Step 4 (commit):** `git add -A && git commit -m "chore: scaffold 100-days folders and journal"`

---

### Task 2: README progress tracker

**Files:**
- Create: `README.md`

Contents: project intro, how-it-works (daily format + two rules), phase overview table, and a **100-item checklist** grouped by phase (`- [ ] Day NN — <topic>` for days 1–10 with real Phase 0 topics; days 11–100 as `- [ ] Day NN` placeholders to be filled per phase).

- [ ] **Step 1:** Write `README.md` with intro + daily format + phase table.
- [ ] **Step 2:** Append the 100-day checklist (days 1–10 titled, 11–100 numbered).
- [ ] **Step 3 (verify):** Checklist contains exactly 100 `- [ ] Day` lines.
- [ ] **Step 4 (commit):** `git add README.md && git commit -m "docs: add README progress tracker"`

---

### Task 3: Phase 0 day-by-day (days 1–10)

**Files:**
- Create: `phase-0-setup/day-01/README.md` … `phase-0-setup/day-10/README.md`

Each day's `README.md` follows the daily format: **Learn** (concept + one specific short resource), **Build** (the 20-min task with starter guidance), **Log** (what to record). Days build toward the Phase 0 capstone: exploring the Titanic dataset.

Day topics:
1. Set up Google Colab; run first notebook cell.
2. Python refresher in a notebook: lists, dicts, functions.
3. NumPy arrays — create, index, basic math.
4. NumPy — vectorized operations & why they matter.
5. Pandas — load a CSV into a DataFrame.
6. Pandas — select rows/columns, filter.
7. Pandas — summary stats (`describe`, `mean`, `value_counts`).
8. Matplotlib — first plot (histogram of one column).
9. Matplotlib — scatter / bar to compare two columns.
10. **Capstone:** load Titanic dataset, answer 3 questions about it, plot one finding.

- [ ] **Step 1:** Create `day-01` through `day-10` folders each with a `README.md` using the format above and the topic for that day.
- [ ] **Step 2 (verify):** 10 day folders exist, each with a non-empty `README.md`.
- [ ] **Step 3 (commit):** `git add phase-0-setup && git commit -m "docs: add Phase 0 day-by-day (days 1-10)"`

---

### Task 4: Cross-link and kickoff note

**Files:**
- Modify: `README.md` (add a "Start here → Day 1" link)

- [ ] **Step 1:** Add a prominent "👉 Start with [Day 1](phase-0-setup/day-01/README.md)" line near the top of `README.md`.
- [ ] **Step 2 (verify):** Link path resolves to an existing file.
- [ ] **Step 3 (commit):** `git add README.md && git commit -m "docs: add start-here link"`

---

## Self-Review

- **Spec coverage:** README tracker ✓ (deliverable 2), folder skeleton + journal ✓ (deliverable 3), Phase 0 days 1–10 ✓ (deliverable 4), spec already committed ✓ (deliverable 1). Daily format, two rules, Colab tooling all reflected in README + day files.
- **Placeholder scan:** Days 11–100 are intentionally numbered-only per spec ("detailed just-in-time") — this is a documented decision, not a plan gap.
- **Consistency:** Folder names match the spec repo layout; phase numbering 0–5 consistent throughout.
