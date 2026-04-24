# NENBOT: Hunter x Hunter-Only RAG Chatbot

## Overview

NENBOT is a Retrieval-Augmented Generation chatbot designed for a student AI competition. The system answers only Hunter x Hunter questions and project team information. It refuses unrelated topics before generation, uses a local vector database for Hunter x Hunter knowledge, and stores short-term session memory for follow-up questions.

## Objectives

- Build a focused Hunter x Hunter chatbot using RAG.
- Prevent unrelated answers through a strict domain guard.
- Provide reliable team information through structured JSON.
- Support short-term conversation memory for the last 8 interactions.
- Support typo-tolerant aliases and dynamic answer styles.
- Deliver a clean live demo interface and explainable architecture.

## System Capabilities

- Answers questions about characters such as Gon, Killua, Kurapika, Hisoka, Chrollo, Netero, Meruem, and the Royal Guards.
- Explains Nen basics, principles, categories, restrictions, and abilities.
- Summarizes arcs including Hunter Exam, Heaven's Arena, Yorknew City, Greed Island, Chimera Ant, and Election.
- Answers team questions about full name, academic level, age, university, and field of study when present in `team.json`.
- Remembers recent conversation turns for follow-up questions such as pronouns or references.
- Detects question type and adapts answer style for identity, definition, explanation, list, comparison, arc summary, ability, relationship, team, memory follow-up, and refusal questions.
- Streams answer tokens in the live UI through `/chat/stream`.
- Refuses unrelated topics like math, politics, sports, programming, and unrelated anime.

## Technologies Used

- FastAPI for the backend API.
- Pydantic for request and response validation.
- Groq API with `llama-3.1-8b-instant` for answer generation.
- `sentence-transformers/all-MiniLM-L6-v2` for embeddings.
- ChromaDB for persistent local vector search.
- HTML, CSS, and JavaScript for the demo frontend.

## RAG Architecture

```text
User
-> Frontend chat UI
-> FastAPI backend
-> Intent/domain filter
-> Retriever
-> Memory manager
-> Prompt builder
-> Groq LLM
-> Final answer
```

The ingestion pipeline loads local Markdown files from `backend/data/hxh`, chunks the text, embeds each chunk with MiniLM, and stores the vectors in ChromaDB. At chat time, Hunter x Hunter questions are embedded and matched against ChromaDB. The retrieved context, memory, and user question are assembled into a controlled prompt for the Groq model.

## Knowledge Base Structure

The local Hunter x Hunter knowledge base is organized by topic: overview, main characters, supporting characters, Nen system, advanced Nen, arcs, factions, abilities, locations, Hunter Association, Greed Island, Chimera Ants, Phantom Troupe, Zoldyck family, Succession Contest, glossary, and common Q/A examples. Each file uses headings and short factual sections to improve retrieval.

Additional files cover story timeline, villains, Nen category examples, dedicated arc files, Kurta Clan, Kakin Empire, Greed Island cards, relationships, and themes.

## Memory Mechanism

Each frontend session has a session id stored in the browser. The backend keeps an in-memory history per session and stores user and assistant messages with intent/entity metadata. The memory is trimmed to the latest 8 interactions. Session state also stores the last Hunter x Hunter entity and last team member.

```text
User: Who is Kurapika?
User: What is his Nen ability?
```

The second question can be interpreted using the previous turn.

## Domain Restriction Logic

The backend classifies each message into one of four intents:

- `hxh_knowledge`: uses Hunter x Hunter retrieval and LLM generation.
- `team_info`: uses structured team JSON lookup.
- `allowed_smalltalk`: answers short usage/help/memory questions.
- `out_of_scope`: refuses before calling the LLM.

This means unrelated prompts do not reach the language model. The refusal message explains that NENBOT is limited to Hunter x Hunter and project team information.

The classifier uses exact aliases, manual typo aliases, fuzzy matching, and vague HxH terms such as `hunter`, `nen`, `troupe`, `zoldyck`, `chimera`, and `greed island`. Team detection runs before refusal and uses `team.json` names and aliases.

## Team Information Logic

Team information is stored in `backend/data/team/team.json`. The system performs deterministic lookup by full name, aliases, first name, last name, every name token, and fuzzy typo matches. Team answers do not rely on Groq.

## Streaming Response Mode

NENBOT provides `/chat/stream` for real-time demo answers. The backend returns Server-Sent Events using FastAPI `StreamingResponse`. For Hunter x Hunter answers, Groq is called with `stream=True`. For team information, smalltalk, and refusals, deterministic text is streamed in small chunks. At the end, the backend sends metadata for the UI. The public frontend displays only safe metadata such as topic, answer style, team member, and memory status.

## Error Handling

The system validates empty messages and session ids with Pydantic. It returns useful API errors for missing Groq API keys, Groq failures, retrieval problems, empty vector indexes, and ingestion errors. The frontend displays connection and backend errors in the chat area.

## Screenshots Placeholder

Add screenshots here before PDF export:

- Frontend home screen.
- Hunter x Hunter answer with public-safe metadata chips.
- Follow-up question using memory.
- Team information answer.
- Out-of-scope refusal.

## Future Extensions

- Add more Hunter x Hunter source documents.
- Add PDF export for the report.
- Add persistent database-backed memory.
- Add admin UI for updating team information.
- Add evaluation tests for retrieval quality and refusals.

## Conclusion

NENBOT satisfies the competition requirements by combining a strict domain guard, local RAG, structured team lookup, short-term memory, and a clean demo UI. The architecture is modular and easy to explain, making the project suitable for live demonstration and source code inspection.
