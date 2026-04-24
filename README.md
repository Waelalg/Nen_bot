# NENBOT

NENBOT is a competition-ready Retrieval-Augmented Generation chatbot specialized in Hunter x Hunter and project team information. It uses a strict intent guard before generation, retrieves local Hunter x Hunter context from ChromaDB, stores the last 8 interactions per browser session, and refuses unrelated questions.

## Features

- Hunter x Hunter-only answers for characters, Nen, arcs, groups, abilities, events, and lore.
- Deterministic team information answers from `backend/data/team/team.json`.
- Strict intent classes: `hxh_knowledge`, `team_info`, `allowed_smalltalk`, and `out_of_scope`.
- Typo-tolerant HxH aliases such as `kilua` -> Killua and `phantom troop` -> Phantom Troupe.
- Dynamic question typing for identity, definition, explanation, list, comparison, arc summary, ability, relationship, team profile, team field, memory follow-up, and refusal answers.
- Session memory with the last 8 user-assistant interactions.
- Memory state for last Hunter x Hunter entity and last team member, enabling pronoun follow-ups.
- Source-grounded RAG responses internally, with public-safe metadata shown in the UI.
- Polite refusals for math, politics, sports, programming, unrelated anime, and general questions.
- FastAPI backend with `/chat`, `/chat/stream`, `/reset`, `/health`, `/ingest`, `/team`, and optional debug `/sources`.
- Real-time streamed answers through `/chat/stream` using FastAPI `StreamingResponse` and Groq `stream=True`.
- Polished single-page frontend for live demos.

## Tech Stack

- LLM: Groq API with `llama-3.1-8b-instant`
- Embeddings: `sentence-transformers/all-MiniLM-L6-v2`
- Vector database: ChromaDB
- Backend: FastAPI + Pydantic
- Frontend: HTML, CSS, JavaScript
- Memory: in-memory per-session store, trimmed to 8 interactions

## Architecture

```text
User
-> Frontend streaming chat UI
-> FastAPI backend `/chat/stream`
-> Intent/domain filter
-> Retriever or structured team lookup
-> Memory manager
-> Prompt builder
-> Groq LLM streaming mode
-> Token stream + final metadata
```

Team questions are answered directly from structured JSON for reliability. Out-of-scope questions are refused before they reach the LLM.

## Project Structure

```text
backend/
  app/
    main.py
    config.py
    models/schemas.py
    routes/chat.py
    services/
      chat_service.py
      intent_service.py
      llm_service.py
      memory_service.py
      question_service.py
      prompt_service.py
      retrieval_service.py
      team_service.py
    rag/
      chunker.py
      ingest.py
      embeddings.py
      vector_store.py
  data/
    hxh/
      abilities.md
      arcs.md
      characters_main.md
      characters_supporting.md
      chimera_ants.md
      factions_groups.md
      glossary.md
      greed_island.md
      hunter_association.md
      nen_advanced.md
      nen_system.md
      overview.md
      phantom_troupe.md
      qa_examples.md
      succession_contest.md
      world_locations.md
      zoldyck_family.md
    team/team.json
docs/
  report_content.md
  demo_script.md
frontend/index.html
```

## Setup

Recommended runtime: Python 3.11 or 3.12. Python 3.13+ can work if all ML dependencies provide wheels for your platform, but Python 3.11/3.12 is the safest choice for the live demo.

1. Create and activate a virtual environment.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

2. Install dependencies.

```powershell
pip install -r requirements.txt
```

3. Create `.env` from `.env.example` and add your Groq key.

```powershell
Copy-Item .env.example .env
```

Required environment variables:

```text
GROQ_API_KEY=your_groq_api_key
GROQ_BASE_URL=https://api.groq.com/openai/v1
GROQ_MODEL=llama-3.1-8b-instant
EMBEDDING_MODEL=sentence-transformers/all-MiniLM-L6-v2
CHROMA_DIR=./backend/chroma_db
MEMORY_TURNS=8
MAX_CONTEXT_CHUNKS=5
ALLOWED_SMALLTALK=true
```

4. Edit `backend/data/team/team.json` with real team details. The current file is a safe template and does not invent missing personal information.

5. Build the vector database.

```powershell
python backend/app/rag/ingest.py
```

6. Run the API.

```powershell
uvicorn backend.app.main:app --reload
```

7. Open the frontend.

For hosted/same-origin mode, open:

```text
http://127.0.0.1:8000/
```

You can also serve the static frontend separately for local testing:

```powershell
python -m http.server 5500
```

Then visit `http://localhost:5500/frontend/index.html`.

## API

- `GET /health`: service status and indexed chunk count.
- `POST /chat`: chat with domain guard, memory, retrieval, and metadata.
- `POST /chat/stream`: same behavior as `/chat`, but streams answer tokens as Server-Sent Events and sends final metadata.
- `POST /reset`: clear one session's memory.
- `POST /ingest`: rebuild ChromaDB from local Hunter x Hunter files.
- `GET /team`: inspect structured team data.
- `GET /sources`: inspect indexed chunk count.

Example:

```json
{
  "session_id": "demo-session",
  "message": "Who is Kurapika?"
}
```

## Demo Checklist

- Ask `Who is Kurapika?`
- Ask `What is his Nen ability?` to show memory.
- Ask `Who is kilua?` to show typo-tolerant HxH detection.
- Ask `List all Nen types?` to show dynamic list formatting.
- Ask `Compare Gon and Killua?` to show comparison formatting.
- Ask `Who are your team members?`
- Ask `Who is Fodhil?`, then `How old is he?` to show team memory.
- Ask `Tell me about Naruto` to show refusal.

## Streaming Response Mode

NENBOT supports real-time streamed answers through `/chat/stream`. The backend performs intent detection, retrieval, prompt construction, then uses Groq streaming mode for Hunter x Hunter answers. Team answers and refusals are deterministic and streamed as small chunks. The frontend renders tokens as soon as they arrive and displays public-safe metadata chips after the stream completes.

## Hosting Notes

- Never put `GROQ_API_KEY` in frontend code. Keep it only in the server environment or `.env` on the backend host.
- The frontend uses same-origin API calls when hosted with the backend. For local development on port 5500, it falls back to `http://localhost:8000`.
- For a separate frontend/backend deployment, set `localStorage.nenbot_api_base` in the browser or replace API routing at the hosting layer. Do not store secrets in localStorage.
- Do not commit `.env` or generated `backend/chroma_db/`; both are ignored.

```text
User
-> Frontend streaming chat UI
-> POST /chat/stream
-> Intent + Retrieval + Prompt
-> Groq stream=True
-> Token stream to UI
-> Final metadata + memory update
```

## Knowledge Base Coverage

The local RAG corpus covers overview, story timeline, main/supporting/villain characters, Nen basics and advanced techniques, Nen category examples, all major arcs, dedicated arc files, Hunter Association, Phantom Troupe, Zoldyck family, Kurta Clan, Kakin Empire, Greed Island cards, abilities, relationships, themes, glossary, and 50+ Q/A examples.

## Troubleshooting

- If ChromaDB installation fails on Windows, use Python 3.11 or 3.12. Python 3.14 often forces native builds for `chroma-hnswlib`.
- If `localhost:5500` refuses connection, start the frontend server with `python -m http.server 5500` in a second terminal.
- If HxH answers say the knowledge base is empty, rerun `python backend/app/rag/ingest.py`.
- If Groq calls fail, verify `GROQ_API_KEY` in `.env`.

## Notes

- Keep `.env` private. Do not commit real API keys.
- If `/chat` says retrieval has no data, run `python backend/app/rag/ingest.py`.
- If team answers show `Not provided`, update `backend/data/team/team.json` with real competition details.
