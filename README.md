# LoopTracker

**A concept graph that refuses to let you restart the tutorial.**

Self-taught engineers lose the thread the same way every time: watch a tutorial, take scattered
notes, come back a week later, remember nothing, start over. LoopTracker replaces the notes with a
graph of what you actually know — each node a concept, each edge a dependency — and keeps a record
of where you stopped, what tripped you up, and what to do next.

Built with React 19, React Flow, TypeScript and an Express server in front of the Gemini API.

---

## What it does

- **Dump anything.** Paste code, a stack trace, or a voice memo. The server extracts the concepts it
  can identify, and merges them into existing nodes instead of spawning duplicates.
- **See the shape of your knowledge.** Every concept is a node on a canvas with a mastery score from
  1 (broken mental model) to 5 (can teach it), positioned where you put it and saved back per user.
- **Resume without re-reading.** "State of mind" answers three questions for any node: where you left
  off, the exact friction point, and the next concrete step.
- **Get tested on the cold ones.** A daily Feynman warm-up picks your weakest nodes and asks you to
  explain the mechanism from first principles. The answer is graded for clarity, jargon and missing
  pieces, and the score updates the node.
- **Ask instead of guessing.** A voice coach holds a two-way conversation over a WebSocket.

## Architecture

```
browser ─── React 19 + Vite 8 + React Flow ────┐
                                               │  REST /api/*  +  WS /ws/voice
                                        Express 4 (tsx, single process)
                                               │
                        ┌──────────────────────┼──────────────────────┐
                   Gemini 3.8 Flash      Firebase Auth +          JSON store
                 (@google/genai, server)  Firestore (per user)   (data/db.json)
```

- **Client** — Vite dev server in development; in production Express serves the built SPA from
  `dist/`, so one process runs the whole app.
- **Server** — TypeScript executed directly by `tsx`. All Gemini calls happen here; the API key
  never reaches the browser.
- **Persistence** — signed-in users sync to Firestore through Firebase Auth. Without credentials the
  server falls back to a JSON file at `data/db.json`, so the app runs offline for development.
- **Failure handling** — every model call is wrapped in a timeout with a deterministic fallback, so a
  slow or missing API key degrades the feature instead of breaking the request.

## API

| Method | Route | Purpose |
|---|---|---|
| `GET` | `/api/health` | Liveness and model configuration check |
| `GET` | `/api/graph` | Full concept graph for the current user |
| `GET` | `/api/concepts/:id` | One concept with its relationships |
| `PUT` | `/api/concepts/:id` | Update a concept (including mastery) |
| `PUT` | `/api/concepts/:id/position` | Persist canvas position after a drag |
| `DELETE` | `/api/concepts/:id` | Remove a concept |
| `POST` | `/api/relationships` | Create an edge between two concepts |
| `DELETE` | `/api/relationships/:id` | Remove an edge |
| `POST` | `/api/process-input` | Text or voice → extracted, merged concepts |
| `GET` | `/api/feynman/cold-nodes` | Nodes due for recall, lowest mastery first |
| `POST` | `/api/feynman/question` | Generate a first-principles question for a node |
| `POST` | `/api/feynman/grade` | Grade an answer, return score + friction point |
| `POST` | `/api/concepts/:id/state-of-mind` | Where you left off, friction, next step |
| `POST` | `/api/reset-seed` | Restore the seeded demo graph |

## Data model

`Concept` carries the title, summary, raw notes, mastery score, canvas position, tags, last friction
point, suggested next step and review date. `ConceptRelationship` joins two concepts with one of
`prerequisite_of`, `part_of`, `related_to`, `derived_from`. `LearningState` is an append-only record
of every mastery change with its trigger (`feynman_test`, `session_dump`, `review`,
`manual_adjustment`) — so progress is auditable rather than a number that quietly drifts.

## Running it

```bash
npm install
cp .env.example .env        # add GEMINI_API_KEY
npm run dev                 # Express + Vite on one port
npm run build               # production bundle into dist/
npm start                   # serve dist/ and the API from Express
npm run lint                # tsc --noEmit
```

Firebase is optional. Set the Firebase config values to sync per user; leave them out and the app
uses the local JSON store.

## Design

Two themes with no shadows and 1px borders — "Arctic Archive" (light, weathered chalk substrate,
Nordic iron text) and "Lunar Eclipse" (dark, midnight substrate, pale moonbeam text). Status colour
is reserved for meaning: cold red for a broken mental model, amber for shaky, emerald for mastered.

## Status and limits

- Gemini is required for extraction, grading and briefings. Without a key the app still renders a
  graph and can be edited by hand.
- The `server/*_test.js` files are manual harnesses, not a CI suite. A proper Vitest layer over the
  graph mutations is the next thing I'd add.
- Single-user data model; multi-tenant access rules live in `firestore.rules` but are not exercised
  by tests yet.
