# QuizForge 🔥

> **Part 1 of 3 in a series.** `quizforge` (this repo) is the v1 built for
> Build With AI: Basics. It was extended as `quizforge-live` (GenAI Works
> Open Agent Hackathon 2026, Wildcard) and ported as `quizforge-otari`
> (Mozilla Otari Devs Wilding). Three repos, three contests, one product
> line — start here only if you want the original proof of concept.

**Paste study material → get a study guide, a graded quiz, an answer key, and a spaced-repetition review plan.**

QuizForge is a proof-of-concept built fresh for the **Build With AI: Basics** hackathon. It turns the study text you already have — notes, a textbook section, an exam guide — into active self-testing, which beats re-reading every time.

## How it works
1. **Paste or upload** your study text (or click *Load sample material* for a first-responder exam excerpt).
2. **Forge my quiz** — an AI engine (free-tier Groq or OpenRouter) reads the material and writes a study guide plus multiple-choice and short-answer questions. No API key? A built-in **offline heuristic engine** generates a cloze-style quiz from the text itself, so the app always works.
3. **Take the quiz** in the page, hit **Check my answers**, and see your score, per-question explanations, the topics you missed, and a **review plan** that schedules those topics at +1, +3, and +7 days.

## Run it
Requirements: **Python 3.10+** — nothing else. The server uses only the standard library; there is nothing to pip install.

```bash
python3 app.py
# then open http://localhost:8765
```

Optional — enable the AI engine with a free-tier key (either variable works; Groq is tried first):

```bash
cp .env.example .env   # then paste your key into .env
# or: export GROQ_API_KEY=...  /  export OPENROUTER_API_KEY=...
```

Set `PORT` to change the listen port (default 8765).

## Project layout
| File | What it is |
| --- | --- |
| `app.py` | Zero-dependency web server: UI, `/sample`, `/health`, `POST /api/generate` |
| `generator.py` | Generation engine: Groq → OpenRouter → local heuristic fallback chain |
| `static/index.html` | The whole front end (HTML + CSS + JS in one file) |
| `sample_data/first-responder-sample.txt` | Demo study material (excerpt of the author's Gumroad study guide) |
| `scope.md` / `prd.md` / `spec.md` | Product scope, requirements, and technical specification |
| `SUBMISSION-DRAFT.md` | The Devpost submission text |
| `BUILD-LOG.md` | How this was built and verified, plus the pre-submission checklist |

## Design notes
- **Every question is validated** before it reaches the page — malformed AI output is dropped, and a bad provider response automatically falls back to the next engine.
- **Honest labeling:** the UI tells you which engine forged your quiz.
- **Free-only:** no paid APIs, no accounts, no database.
