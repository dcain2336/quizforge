# QuizForge — Scope

## The problem
Students and exam candidates sit on piles of study material — notes, textbook sections, PDF guides — but turning that material into good practice questions by hand is slow, so most people just re-read and hope. Re-reading is one of the weakest study methods; self-testing is one of the strongest.

## What QuizForge does
QuizForge takes study material the user already has (pasted text or an uploaded plain-text file) and forges it into a complete study session in seconds:

1. A **study guide** — the key concepts of the material, each tied to the sentence that explains it.
2. A **quiz** — a mix of multiple-choice and short-answer questions generated from the material, with plausible distractors.
3. An **answer key with explanations** — every question graded in the browser, with the source statement shown for misses.
4. A **spaced-repetition review plan** — the topics the learner missed, scheduled for review at +1, +3, and +7 days.

## In scope (this build)
- Single-page web app, zero-dependency Python server (standard library only).
- Paste text or upload a `.txt`/`.md` file; one-click bundled sample (an excerpt of the author's first-responder exam study guide).
- Question generation via a free-tier LLM API when a key is configured (Groq first, OpenRouter second).
- A fully local heuristic fallback engine — no key, no network — so the app always works.
- In-browser grading, answer key, and review plan.

## Out of scope (deliberately)
- Accounts, saved history, or a database (a proof-of-concept keeps state in the page).
- PDF parsing inside the app (users paste text; the demo sample was extracted beforehand).
- Paid tiers or any spend — the whole stack is free.

## Who it is for
Anyone studying for anything with text-based material: certification candidates (the demo uses first-responder exam content), students working from lecture notes, and homeschool families turning a chapter into a quiz.
