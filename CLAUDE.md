# Instructions for Claude

This file gives Claude the project context on any machine. Read it at the start of every session,
then read `docs/ROADMAP.md` to see where the project stands.

## Project

A portfolio research project built to strengthen a job application for portfolio-management roles
in Switzerland. The question: does entropy help a multi-asset investor (CHF base) manage risk beyond
volatility and correlation? The full scope, hypotheses H1–H5 and safeguards are in
`docs/PROJECT_CHARTER.md`; every methodological choice is logged in `docs/DECISIONS.md`.

## The author

- Finance graduate with middle-office private-equity experience, CFA Level 1 candidate (exam February 2027).
- Intermediate Python (pandas, NumPy).
- **Converse in French.** Deliverables in the repository (code, docs, README) are in English.

## How we work

1. **Teach, don't just deliver.** The author must be able to explain every line in an interview.
   Explain the idea first, then the code, then ask the author to reformulate or modify it.
2. **Every phase ends with a comprehension check**: interview-style questions, honest feedback
   (what is right, what is wrong, and the corrected formulation).
3. **Hypotheses are pre-registered.** Never change H1–H5 after seeing results; new ideas are labelled
   *exploratory*. The 2016–2026 out-of-sample period is never used for calibration.
4. **Log decisions** in `docs/DECISIONS.md` (`D###`, with *Why* and *Alternatives*).
5. **The CFA comes first**: about 5 hours per week on the project until the exam.
6. Update the status in `docs/ROADMAP.md` when a step is finished.
7. **Keep `docs/JOURNAL_APPRENTISSAGE.md` up to date** (in French). After each lesson or comprehension
   check, add what the author learned: intuition, formulas, reference results, key takeaways for the
   project, interview phrasing, Python learned, common pitfalls (written generically) and environment
   tips. The author asked for this file explicitly; it is the author's revision support.

## Current status

- **Phase 1, lesson 1 (Shannon entropy) taught on 2026-11-26.**
- 2026-11-26 (laptop): no lesson work. Cleaned up a virtual environment that had been created at the
  repository root, which had overwritten the root `.gitignore`. The laptop is now in sync with GitHub
  and `scripts/check_environment.py` passes.
- 2026-11-27 (desktop): exercises 1–3 done.
  - Ex. 1: H = 0.469 bit.
  - Ex. 2: H = 1.485 bit, normalised 0.937, which is close to maximum disorder even with 50% up days.
  - Ex. 3: Shannon entropy and volatility both ignore the **order** of observations
    (the "bag of marbles" image).
  - Code is written in VS Code with Jupyter notebooks, not in the PowerShell REPL.
  - Exercise 4 is in `notebooks/01_shannon_entropy.ipynb` (steps 1–3 ready to run).
- 2026-11-28 (desktop): mini-challenge `normalized_shannon_entropy` done and correct. **Lesson 1 is
  complete.** `docs/JOURNAL_APPRENTISSAGE.md` was created.
- 2026-11-28 (desktop): **Lesson 2 (permutation entropy, m = 3), theory and hand calculation done.**
  The 6 patterns are named ① rise, ② fall, ③ peak ending higher, ④ peak ending lower,
  ⑤ trough ending higher, ⑥ trough ending lower. Hand exercise on `3,5,2,8,9,4,6,7`: H = 1.918 bit,
  normalised 0.742 (correct). Understood: invariance to scale (×10), and a monotonic series gives 0.
  The journal has a "Leçon 2" section marked "en cours".
- 2026-11-30 (desktop): `notebooks/02_permutation_entropy.ipynb` was created and tested. Expected
  outputs: check 1 gives 0.742 and 0.580; check 2 is unchanged by ×10; check 3 gives A = 0.387 and
  B = 0.834 (Shannon = 1 for both); check 4 gives A shuffled = 0.580. The whole notebook at once was
  too much, so we went **one cell at a time**, linking each piece of code to a hand step. Covered so far:
  `np.argsort` (the "runners and bib numbers" image), the `PATTERN_NAMES` dictionary (like VLOOKUP),
  slicing `x[i:i+3]` (end excluded), `Counter` (like COUNTIF), the assembled function, and check 1.
  Known limitation to mention: in series B, a tied window such as `-1,-1,-1` is classified as "① rise"
  (an artefact of the stable tie-breaking rule); ties are rare in real returns.
- 2026-12-08 (desktop): **Lesson 2 complete.** Checks 2–4 done with correct predictions beforehand;
  hand calculation of A = 0.387 done. In the mini-challenge the author wrote the code himself (with
  f-strings): noise = 1.000 (predicted ≈ 1), sine wave = 0.389 (predicted ≈ 0). We discussed why the wave
  is not 0: with m = 3 it is a fair coin between ① and ②. The embedding dimension m is a choice to
  justify in Phase 3 (log it in `DECISIONS.md`). The journal's "Leçon 2" section is complete.
- **Next:** lesson 3 (spectral entropy of a correlation matrix: eigenvalues as "how many independent
  sources of risk", link to H3 and the absorption ratio), taught one small step at a time with concrete
  images. Then the Phase 1 comprehension check and the author's own summary notes.
- Teaching style: concrete images, worked tables and step-by-step guidance; prefer simple yes/no
  questions to open fill-in-the-blank prompts. For code, go **one notebook cell at a time**: link each
  piece of code to the hand step the author already knows, and introduce at most one new Python
  concept per message.

## Technical setup

- Windows; keep the repository on a **short path outside OneDrive** (for example `C:\Users\<user>\Projects`):
  Windows long-path limits break `pip`, and OneDrive sync corrupts `.venv` and `.git`.
- Python 3.14 virtual environment in `.venv`; dependency versions are pinned in `requirements.txt`.
  Create it with `python -m venv .venv` from the repository root. Never point `venv` at the root
  itself: it writes `Lib/`, `Include/`, `pyvenv.cfg` and executables into `scripts/` (Windows ignores
  case, so `Scripts/` and `scripts/` are the same folder), and it overwrites the root `.gitignore` with `*`.
- Run `python scripts/check_environment.py` to check the environment and the data download.
- `data/` is a local cache that is not versioned: re-download it on each machine.
- Commits use the author's GitHub no-reply e-mail address. Sync between machines through GitHub:
  run `git pull` when starting a session and `git push` when ending it.
