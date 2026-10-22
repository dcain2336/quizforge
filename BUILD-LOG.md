# QuizForge — Build Log

**Competition:** Build With AI: Basics (Devpost) — $2,500 — deadline **Mon Oct 26, 2026, 5:00 PM EDT**
**Build date:** Thu Oct 22, 2026 (from-scratch build session, greenlit by Scott ~12:17 EDT)
**Location:** `~/workspace/goals/hackathon-entry-campaign/files/build-with-ai/quizforge-fresh/`

## Fresh-code compliance
Per the verified contest rule (project must start from an empty folder during the submission period; old ideas fine, old code not), **everything in this directory was written new in this session**. No previously staged QuizForge code was copied, adapted, or re-skinned — the only pre-existing artifact consulted was `files/build-with-ai-basics/SUBMIT.md`, read for the *concept* and the Devpost form requirements (public repo with scope.md + prd.md + spec.md, 1–3 min demo video, short description). The one non-code reuse is demo *content*: `sample_data/first-responder-sample.txt`, an excerpt of Scott's own Gumroad study guide ("First Responder Exam Study Companion"), used purely as sample input text.

## What was built
A zero-dependency Python web app (standard library only — `python3 app.py`, no pip installs):

| File | Lines | Role |
| --- | --- | --- |
| `app.py` | 117 | Threaded HTTP server: `GET /` (UI), `GET /sample`, `GET /health`, `POST /api/generate` |
| `generator.py` | 288 | Generation engine with a 3-level fallback chain (below) |
| `static/index.html` | 206 | Entire front end: paste/upload, guide, interactive quiz, grading, answer key, review plan |
| `sample_data/first-responder-sample.txt` | — | One-click demo material (first-responder exam excerpt) |
| `scope.md`, `prd.md`, `spec.md` | — | The doc trio the competition requires in the public repo |
| `README.md`, `.env.example` | — | Run instructions + optional free-tier key configuration |

Per Scott's standing contest rule, **every line of code carries a plain-English comment** explaining what it does.

### Generation chain (generator.generate)
1. **Groq** free tier (`openai/gpt-oss-120b`) when `GROQ_API_KEY` is set.
2. **OpenRouter** free model (`meta-llama/llama-3.3-70b-instruct:free`) when `OPENROUTER_API_KEY` is set.
3. **Local heuristic engine** — sentence/key-term extraction builds cloze-style MCQs (distractors sampled from other key terms) and fill-in short answers. No network, no key: the demo can never hard-fail.

LLM output is validated question-by-question (option count, answer-index range, non-empty stems/answers); <3 valid questions = provider failure → next fallback. Input is capped at 12,000 chars; <200 chars is rejected with guidance. The UI honestly labels which engine produced the quiz.

## Verification (all executed 2026-10-22)
- `python3 -m py_compile app.py generator.py` → **OK**.
- **Heuristic engine, direct:** key terms extracted = MOI, NOI, AVPU, SAMPLE, OPQRST, DCAP-BTLS, Airway → 8 questions (5 MCQ + 3 short), 7 guide entries; every MCQ's `options[answer_index] == answer`. (One quality fix during the session: the generic adjective "Normal" was ranking as a key term and producing a weak cloze item; it was added to the term stop-list and the term set re-verified.)
- **HTTP, offline mode (no keys):** `GET /health` → `{"status":"ok","app":"quizforge"}`; `GET /` → 200, 18,638 bytes; `GET /sample` → 200, 2,315 bytes; `POST /api/generate` → source `heuristic`, 8 questions, keys consistent.
- **Error paths:** too-short text → HTTP 400 with a user-actionable message; unknown route → HTTP 404 JSON.
- **Upstream drift caught & fixed live:** the first-choice Groq model slug (`llama-3.3-70b-versatile`) returned HTTP 404 — Groq has retired it. `GET /v1/models` with the mesh key showed 11 models; the code now uses `openai/gpt-oss-120b` (spec.md updated to match). The fallback chain absorbed the failure exactly as designed — the app returned heuristic quizzes throughout.
- **HTTP, AI mode (mesh Groq key loaded via env):** `POST /api/generate` → source `llm:groq`, **8 questions (5 MCQ + 3 short), 8 guide entries, all answer keys consistent**. Sample quality: "What is the normal adult respiratory rate range?" with distractors 8–12 / **12–20** / 20–30 / 30–40 breaths/min; "Which airway adjunct is appropriate for an unresponsive patient with no gag reflex?" → OPA. End-to-end generation latency ≈ 12–17 s on the free tier.

## Remaining before submission
1. **Public GitHub repo** — create under Scott's account (`dcain2336`), push this directory (the repo must contain `scope.md`, `prd.md`, `spec.md`). *Repo creation for Scott's account has historically gone through the live browser with his saved session — a parent-agent/browser step.*
2. **Demo video (1–3 min, screen-recorded)** — the entry's main judged artifact (reviewers don't run code). Script: run `python3 app.py` → Load sample material → Forge my quiz (AI engine) → answer 2–3 questions (miss one on purpose) → Check answers → show score, explanation, review plan, answer key. *Recording is a Scott/browser-side step.*
3. **Devpost form** — paste the description from `SUBMISSION-DRAFT.md`, attach repo URL + video, confirm category/tags on the form. Deadline **Oct 26, 5:00 PM EDT**.
4. **Scott's gates:** none for the build itself. The submission click itself is covered by his standing contest authority (submit as him), but repo creation + video are the two human-side items above.
5. **Optional polish if time allows:** pre-warm one recorded run so the video uses the AI engine (needs a key in `.env` on the recording machine; the mesh vault key works locally today).

## Cost
$0. Free-tier Groq calls only; all verification local.
