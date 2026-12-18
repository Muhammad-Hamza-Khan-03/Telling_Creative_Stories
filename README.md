# StoryForge: AI Story Branching Editor with Next.js 15, React Flow, Tiptap and a FastAPI + Groq Llama 3.3 Backend

StoryForge (repo: telling_creative_stories) is a writing tool for branching stories. You write scenes in a rich-text editor and connect them on a visual story map. At any scene, the AI suggests three possible next directions, each with a title, summary, opening paragraph, characters and an impact level. A separate analysis step scores the story's tension curve, character development, theme consistency and pacing. The frontend is Next.js 15 with React Flow and Tiptap; the backend is FastAPI calling Llama 3.3 70B on Groq, with a Redis cache.

**Topics:** Next.js 15, React 19, TypeScript, React Flow (xyflow), Tiptap rich text editor, Zustand, Tailwind CSS, shadcn/ui, FastAPI, Python, Groq API, Llama 3.3 70B, LLM JSON mode, prompt engineering, Redis caching, interactive fiction, branching narrative, creative writing tool, story graph, generative AI app.

## What it does

- **Story map.** Scenes are nodes on a React Flow canvas. Connect them to build branches; the app traces every path from start to end.
- **Scene editor.** Tiptap editor (StarterKit) with placeholder text and live character and word count.
- **AI branch suggestions.** For the current scene, the backend asks the model for three different continuations (high, medium and low impact). You pick one or regenerate.
- **Story analysis ("Narrative DNA").** Tension per scene and peak moment, character mentions and relationships, theme consistency, pacing and short insights.
- **Projects and export.** Projects are saved in the browser (`localStorage`). A story branch can be downloaded as TXT, HTML or Markdown.

## Architecture

```mermaid
flowchart LR
    U[Writer] --> UI[Next.js 15 app]
    UI --> MAP[Story map<br/>React Flow]
    UI --> ED[Scene editor<br/>Tiptap]
    MAP --> S[Zustand store<br/>persisted to localStorage]
    ED --> S
    S -->|/api/v1/* rewrite| API[FastAPI backend]
    API --> BR[POST /branches/generate<br/>/branches/regenerate]
    API --> AN[POST /analytics/analyze<br/>/analytics/quick-insights]
    BR --> C{Redis cache<br/>1 hour}
    C -->|miss| G[Groq<br/>llama-3.3-70b-versatile<br/>JSON mode]
    G -.error.-> FB[Fallback branches]
    AN --> KW[Keyword and<br/>statistics analysis]
```

Next.js rewrites `/api/v1/*` to `BACKEND_URL`, so the browser only talks to one origin and the backend does not need open CORS.

## How it works

**Branch generation** (`backend/app/services/ai_service.py`)

1. Build a prompt from the last 500 characters of the scene, plus character names, genre and tone if given.
2. Hash the request into a cache key; return the cached result from Redis if there is one.
3. Call Groq with `response_format={"type": "json_object"}` and a fixed JSON shape in the prompt, then parse it into Pydantic models.
4. On any error, return generic fallback branches so the editor keeps working.

Trimming the context to the last 500 characters keeps token use and latency low; the trade-off is that the model only sees the end of the scene.

**Story analysis** (`backend/app/services/analysis_service.py`) does not use an LLM. It strips HTML, counts emotion and tension keywords per scene, finds capitalised words as likely character names, and computes averages with Python's `statistics` module. It is fast and free, but it is a rough heuristic, not language understanding.

## Tech stack

| Layer | Tools |
|---|---|
| Frontend | Next.js 15, React 19, TypeScript, Tailwind CSS, shadcn/ui |
| Editor and graph | Tiptap 2, React Flow (`@xyflow/react`) |
| State | Zustand with `localStorage` persistence |
| Backend | FastAPI, Pydantic v2, pydantic-settings, Uvicorn |
| AI | Groq API, `llama-3.3-70b-versatile` |
| Cache | Redis (optional) |

## Run locally

Requirements: Node.js 18 or later, Python 3.11, a Groq API key. Redis is optional.

Backend:

```bash
git clone https://github.com/Muhammad-Hamza-Khan-03/telling_creative_stories.git
cd telling_creative_stories/backend
python -m venv .venv && . .venv/bin/activate
pip install fastapi uvicorn pydantic-settings python-dotenv redis groq openai
export GROK_API_KEY=your-groq-key      # the variable is named GROK, but it holds a Groq key
uvicorn app.main:app --reload --port 8000
```

API docs: `http://localhost:8000/docs` (shown while `DEBUG` is true).

Frontend:

```bash
cd ../frontend
npm install
echo "BACKEND_URL=http://localhost:8000" > .env.local
npm run dev            # http://localhost:3000
```

## Known issues

- **`requirements.txt` is a full environment freeze.** It pulls in PyTorch, Transformers and CUDA libraries the code does not use, and it does not list `groq`, which the code imports. The `pip install` line above installs only what is needed.
- **Blocking call in async code.** The synchronous `Groq` client is called inside an `async` function, which blocks the event loop during each request. Use `AsyncGroq` or `await asyncio.to_thread(...)`.
- **Naming.** Settings and comments say "Grok" (xAI) but the client is Groq.
- Rate-limit settings exist in the config but are not enforced.
- No tests.

## Project layout

```text
backend/app/
  main.py                    App, CORS, health, error handlers
  routers/                   branches.py, analytics.py
  services/ai_service.py     Prompt, Groq call, Redis cache, fallback
  services/analysis_service.py  Tension, characters, themes, pacing
  models/schemas.py          Pydantic request and response models
  core/config.py             Settings
frontend/src/
  app/                       Next.js app
  components/                story-map, textEditor, branch-preview, story-branches, narrative-intelligence
  lib/                       api client, story-graph (path tracing), narrative-intelligence engine
  store/store.ts             Zustand store
```

## What this project shows

- Building a generative AI product end to end: prompt design, structured JSON output, caching and fallbacks.
- Front-end engineering with Next.js, React Flow (graph editors) and Tiptap (rich text).
- Python API development with FastAPI and Pydantic.
- Graph algorithms for tracing story paths.

## Author

Muhammad Hamza Khan, Full-Stack AI Engineer, Lahore, Pakistan · [Portfolio](https://muhammadhamzakhan.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/muhammadhamzakhan/) · [GitHub](https://github.com/Muhammad-Hamza-Khan-03)
