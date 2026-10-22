# QuizForge — Product Requirements (PRD)

## Product summary
A web app that converts raw study text into a study guide, a graded quiz with an answer key, and a spaced-repetition review plan — in one click, on a free stack.

## Users
- **Primary:** exam candidates (e.g., EMT/firefighter written exams) studying from guides and notes.
- **Secondary:** students and homeschool educators turning chapters into self-tests.

## User stories
1. As a learner, I paste my study notes and get a quiz in seconds, so I can test myself instead of re-reading.
2. As a learner, I see *why* I missed a question (the source statement), so the miss teaches me something.
3. As a learner, I get a review plan for exactly the topics I missed, scheduled over the next week.
4. As a demo user with no API key, the app still works end-to-end (offline fallback engine).

## Functional requirements
- **FR1** Accept study text by paste or plain-text file upload (minimum ~200 characters).
- **FR2** Offer a one-click sample data set so the app can be evaluated instantly.
- **FR3** Generate a configurable number of questions (6–16): ~60% multiple-choice (4 options, one correct), ~40% short-answer.
- **FR4** Produce a study guide of up to 8 key concepts with their source explanations.
- **FR5** Grade in the browser: MC exactly; short answers with a forgiving normalized comparison.
- **FR6** Show an answer key with explanations, toggleable before or after grading.
- **FR7** Build a spaced-repetition review plan (+1/+3/+7 days) from missed topics only.
- **FR8** Label honestly which engine produced the quiz (AI provider name, or the offline engine).

## Non-functional requirements
- **NFR1** Zero install friction: Python 3 standard library only; `python3 app.py` runs everything.
- **NFR2** Free-only: generation uses free-tier APIs; no paid calls, ever.
- **NFR3** Resilience: if the LLM is unreachable, malformed, or unconfigured, the app falls back automatically — the user always gets a quiz or a clear, actionable error.
- **NFR4** Safety: all user/AI text is HTML-escaped before rendering.

## Success criteria (for this hackathon proof-of-concept)
- A judge can run one command, click "Load sample material", click "Forge my quiz", take the quiz, and see a score, explanations, an answer key, and a review plan — in under three minutes.
