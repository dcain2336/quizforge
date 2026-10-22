# QuizForge — Technical Specification

## Architecture
A single Python process serves everything; there is no build step and no database.

```
Browser (static/index.html — HTML/CSS/JS, all embedded)
   │  POST /api/generate {text, count}
   ▼
app.py (http.server, ThreadingHTTPServer, stdlib only)
   │
   ▼
generator.py — generation engine with a three-level fallback chain:
   1. Groq chat completions (openai/gpt-oss-120b, free tier) when GROQ_API_KEY is set
   2. OpenRouter chat completions (llama-3.3-70b-instruct:free) when OPENROUTER_API_KEY is set
   3. Local heuristic engine (no network, no key)
```

## API
- `GET /` → the single-page UI (`static/index.html`).
- `GET /sample` → the bundled demo study text (plain text).
- `GET /health` → `{"status": "ok", "app": "quizforge"}`.
- `POST /api/generate` with JSON `{"text": string, "count": int (3–20, default 8)}` returns:
  ```json
  {
    "source": "llm:groq" | "llm:openrouter" | "heuristic",
    "guide": [{"term": string, "point": string}],
    "questions": [{
      "type": "mcq" | "short",
      "question": string,
      "options": [string] (4 for mcq, [] for short),
      "answer_index": int (mcq) or -1 (short),
      "answer": string,
      "topic": string,
      "explanation": string
    }]
  }
  ```
  Errors return HTTP 400 with `{"error": string}` carrying a user-actionable message.

## Generation details
- **Input hygiene:** whitespace is flattened and input is capped at 12,000 characters to stay within free-tier token limits; inputs under 200 characters are rejected with guidance.
- **LLM path:** one chat-completion call asks for a strict JSON object (`response_format: json_object`, temperature 0.4). The reply is located by brace-span, parsed, and **validated question-by-question** — malformed MC questions (wrong option count, bad answer index) are dropped; fewer than 3 valid questions counts as provider failure and triggers the next fallback.
- **Heuristic path:** sentences are split into study units; key terms are extracted by frequency (ALL-CAPS acronyms including hyphenated forms like `DCAP-BTLS`, plus repeated capitalized phrases, minus a stop-list). MC questions are cloze items — a key term is blanked from its source sentence, with distractors sampled from the other key terms. Short-answer items are cloze items without options. Guide entries pair each top term with its first defining sentence.
- **Question mix:** ~60% multiple-choice, remainder short-answer.

## Front-end details
- Vanilla HTML/CSS/JS in one file; no frameworks, no external requests.
- Grading is client-side: MC by selected index; short answers by normalized (trimmed, lower-cased) exact-or-contains matching.
- The review plan lists each missed topic once, with review dates computed at +1, +3, and +7 days from today.
- All dynamic text is passed through an `escapeHtml` helper before insertion.

## Configuration
- `PORT` env var (default 8765).
- `GROQ_API_KEY`, `OPENROUTER_API_KEY` env vars, or a project-local `.env` file (see `.env.example`). Both are optional — without them the heuristic engine runs.

## Known limitations
- The heuristic engine's questions are cloze-style; the LLM engine produces richer questions. The UI states which engine ran.
- No persistence: refreshing the page discards the quiz.
- Plain-text input only (paste or .txt/.md upload).
