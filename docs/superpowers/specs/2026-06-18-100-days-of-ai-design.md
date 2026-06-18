# 100 Days of AI — Learning Plan Design

**Date:** 2026-06-18
**Owner:** Anurag (new to AI)
**Status:** Approved

## Learner Profile

- **Background:** Comfortable with basic Python (variables, loops, functions); new to data/ML.
- **Time:** ~30 minutes per day. Consistency is prioritized over intensity.
- **Goal:** Understand ML *fundamentals* — how things actually work, not just calling APIs.
- **Learning style:** Project-first — learn theory in service of building a tiny thing each day.

## Guiding Principle

**Never use a tool as a black box before building a smaller version of it yourself.**
Theory is learned through the smallest possible project that uses it (e.g. understand
gradient descent by coding a 20-line version, not by reading three chapters first).
This reconciles the "fundamentals" goal with the "project-first, 30-min/day" reality.

## Approach Chosen

**Approach A — Bottom-up foundations.** Classic ML → neural nets → modern AI, in order.
Build intuition from the ground up so that by Phase 4, when PyTorch automates the work,
the learner already understands what is happening underneath.

(Rejected: B "modern-first" — too much black-box time, works against the fundamentals goal.
C "course-driven" — less project-first, locks pace to someone else's.)

## Phase Structure

| Phase | Days | Focus | Capstone mini-project |
|-------|------|-------|-----------------------|
| 0 — Setup & Python-for-data | 1–10 | Environment, NumPy, Pandas, plotting | Explore a real dataset (Titanic) |
| 1 — Core ML intuition | 11–30 | Regression, classification, train/test split, overfitting, metrics | Predict house prices + a classifier |
| 2 — Classic algorithms | 31–50 | Logistic regression, decision trees, k-NN, clustering | "ML playground" comparing models |
| 3 — Neural networks from scratch | 51–70 | Neurons, gradient descent, backprop in pure NumPy | A tiny neural net that learns, no framework |
| 4 — Deep learning with PyTorch | 71–88 | Tensors, training loops, a CNN for images | Image classifier (digits / clothing) |
| 5 — Modern AI & capstone | 89–100 | Embeddings, what an LLM is, using an API | One project tying it all together |

## Daily Format (~30 min)

- **5 min — Learn:** one small concept from a specific short resource.
- **20 min — Build:** write or modify a small piece of code using that concept.
- **5 min — Log:** 2–3 sentences in `journal.md` — what was done, what confused.

### Two rules that make 100 days work

1. **Minimum viable day:** on a bad day, just the 5-min Learn + one line of code still counts.
   Never break the chain — a tiny day beats a skipped day.
2. **Every day produces a file:** code committed to git or a note. Visible progress = motivation
   and a portfolio by day 100.

## Tools & Setup

- **Language/libs:** Python + Jupyter notebooks; NumPy, Pandas, Matplotlib, scikit-learn; PyTorch from Phase 4.
- **Environment:** Google Colab to start (zero install, free, browser-based). Option to move
  to a local setup around Phase 3.
- **Repo layout:**

  ```
  100days_of_ai/
  ├── README.md          # progress tracker (checkbox per day) + phase overview
  ├── journal.md         # daily 2-3 sentence logs
  ├── phase-0-setup/
  │   ├── day-01/
  │   └── ...
  ├── phase-1-core-ml/
  └── ...
  ```

- **Tracking:** `README.md` holds the 100-day checklist; daily git commit = the streak.

## Deliverables

1. This spec document (committed to the repo).
2. `README.md` with the 100-day checklist + phase overview.
3. Folder skeleton + `journal.md`.
4. Detailed day-by-day breakdown for **Phase 0 (days 1–10)** so the learner can start immediately.
   Later phases are detailed just-in-time as they are approached, keeping the plan flexible to actual pace.

## Out of Scope (YAGNI)

- Heavy textbook math up front (introduced only as a tiny project needs it).
- Local environment setup before it is needed.
- Detailed day-by-day plans for Phases 1–5 (written just-in-time, not now).
