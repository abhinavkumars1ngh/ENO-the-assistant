# ENO companion backend and web app

I started ENO to help people feel heard and to make everyday life a little easier. The phone companion grew out of the local-first assistant in this repository.

**[Visit the ENO project](https://github.com/abhinavkumars1ngh/ENO-AI)** for the bear, the open device protocol, and contributor instructions. The [Android beta downloads](https://github.com/abhinavkumars1ngh/ENO-the-assistant/releases/tag/android-beta-1) stay here.

This repository documents the earlier Next.js frontend, FastAPI backend, and Apple MLX inference stack.

## Architecture

The system is split into three major layers:

```text
                         ┌──────────────────────┐
                         │      User Device     │
                         │   Browser / Phone    │
                         └──────────┬───────────┘
                                    │
                                    ▼
                         ┌──────────────────────┐
                         │   Next.js Frontend   │
                         │ React + TypeScript   │
                         │      Tailwind        │
                         └──────────┬───────────┘
                                    │
                              WebSocket / API
                                    │
                                    ▼
                         ┌──────────────────────┐
                         │       ngrok          │
                         │   Secure Tunnel      │
                         └──────────┬───────────┘
                                    │
                                    ▼
                    ┌──────────────────────────────┐
                    │       FastAPI Backend        │
                    │     Main Orchestration       │
                    └──────────────┬───────────────┘
                                   │
              ┌────────────────────┼────────────────────┐
              │                    │                    │
              ▼                    ▼                    ▼
       ┌─────────────┐      ┌─────────────┐      ┌─────────────┐
       │ Gemma / Qwen│      │   Qdrant    │      │    Redis    │
       │    + MLX    │      │  Retrieval  │      │ State/Cache │
       └─────────────┘      └─────────────┘      └─────────────┘
              │                    │
              ▼                    ▼
       Local Inference       Memory / RAG
              │
              ├──────────────────────┐
              ▼                      ▼
        ┌─────────────┐       ┌─────────────┐
        │   Whisper   │       │ DuckDuckGo  │
        │ Speech→Text │       │ Web Search  │
        └─────────────┘       └─────────────┘
```

### Request Flow
A typical text request follows this path:

`User` → `Next.js UI` → `WebSocket` → `ngrok` → `FastAPI` → `Conversation / Context` → `Qdrant Retrieval` → `Gemma or Qwen via MLX` → `Token Streaming` → `WebSocket` → `Next.js UI`

When external information is required, the backend can additionally use DuckDuckGo Lite as a web-search tool. For voice input, audio is processed through the local Whisper pipeline before being passed into the normal assistant workflow.

---

## Why Local-First?

ENO was built around a simple question: **What if the assistant didn’t need to send every piece of context to a cloud AI provider?**

Instead of making the backend dependent on a hosted inference API, ENO loads locally available model weights and performs inference entirely on the machine. This gives complete, unmetered control over:

* Which model is being used
* Model quantization
* Inference configuration
* Context construction & Retrieval
* Conversation state & Tool usage
* Data storage & Network boundaries

On Apple Silicon, ENO utilizes **Apple MLX** to make local inference practical and blazing fast, alongside **4-bit quantized model weights** to drastically reduce memory requirements.

---

## Core Components

### Frontend (Next.js + React + TypeScript + Tailwind CSS)
The frontend provides the interaction layer for ENO. It handles the chat interface, real-time streaming responses, markdown rendering (with code blocks), assistant mode selection (Standard vs. Bro), WebSocket communication, and voice interaction UI. The frontend is deployed independently through Vercel.

### Backend (Python + FastAPI)
FastAPI is the central orchestration layer. Rather than having the frontend communicate directly with every service, requests flow through the backend, which coordinates conversation processing, prompt construction, model selection, local inference, retrieval, web search, voice processing, and application state. This keeps the frontend blissfully unaware of the complex AI pipeline underneath.

### Local LLM Inference
ENO currently supports natively locally hosted models including **Gemma 2** and **Qwen**. Inference is handled using Apple MLX on Apple Silicon. Models are explicitly excluded from the Git repository due to their massive size; they are dynamically loaded into unified memory by the backend.

### Quantization
Running massive LLMs locally creates an immediate memory bottleneck. To make this practical on edge hardware, ENO uses **4-bit quantized variants** (e.g., `gemma-2-2b-it-4bit`). This slashes the memory footprint down to ~1.6GB, keeping local inference snappy and leaving room for the Vector DB and OS.

### Memory & RAG (Qdrant & Redis)
* **Qdrant:** Provides the vector storage layer. It houses the global knowledge base (e.g. course PDFs) and conversational memory. When a query is made, relevant context is retrieved via Cosine Similarity (`bge-small` embeddings), mathematically reranked using a highly accurate Cross-Encoder (`bge-reranker-base`), and injected into the prompt. ENO also supports ChatGPT-style chat-specific context attachments (PDFs and clipboard screenshots via Apple Native Vision OCR) which bypass similarity search and inject directly into the immediate conversation context.
* **Redis:** Used as a message broker for Celery backend operations (offloading heavy background PDF chunking/OCR tasks), keeping the API fully asynchronous.

### Voice
ENO supports voice interaction through a fully local speech-processing pipeline using **Whisper**.
`Microphone` → `Audio` → `Whisper` → `Text Transcript` → `Normal ENO Pipeline`

### Web Search
ENO can break out of its local bounds using a robust 4-tier fallback search pipeline (`DuckDuckGo Lite` → `DuckDuckGo Search` → `SearXNG` → `Parallel AI`). The assistant smartly distinguishes between its *Local Knowledge* and *Web Search*, preventing it from being strictly limited to its localized parametric memory.

### Real-Time Streaming
Instead of forcing the user to wait for the entire response to generate, ENO streams the output out of the LLM token-by-token.
`LLM` → `FastAPI` → `WebSocket` → `Next.js Frontend`

---

## Project Orchestration

ENO contains a robust startup/orchestration script (`start_project.py`) that brings the entire multi-service stack together. Instead of manually starting 5 different terminals, this single Python script orchestrates:

* **FastAPI** (Backend)
* **Next.js** (Frontend)
* **ngrok** (Secure Tunneling)
* **Qdrant** (Vector DB - Docker or Local Fallback)
* **Redis** (State)
* **Celery** (Background workers)

It dynamically checks for Docker, routes to local fallbacks if needed, and gracefully handles OS-level port cleanup and shutdown on `Ctrl+C`.

---

## Repository Structure

```text
ENO/
├── frontend/             # Next.js UI
│   ├── app/
│   ├── components/
│   └── package.json
│
├── backend/              # FastAPI Backend
│   ├── api/
│   │   └── websockets.py
│   ├── services/
│   │   └── llm_service.py
│   └── core/
│       └── qdrant_setup.py
│
├── start_project.py      # The Master Orchestrator
├── requirements.txt
├── .gitignore
└── README.md
```

### What Stays Local?
Some components are deliberately excluded from Git via `.gitignore`:
* **Model Weights:** `mlx_models/`, `qwen_local_weights/`, `whisper-tiny-mlx/` (Massive `.safetensors` files)
* **Qdrant Storage:** `storage/qdrant/` (Generated binary database segments)
* **Dependencies:** `venv312/`, `node_modules/` (Platform-specific bloat)

---

## Current State & Roadmap

ENO is an actively developing experiment in understanding end-to-end AI systems.

**Working / Implemented:**
- [x] Local LLM inference (Apple MLX)
- [x] Dual-model support (Gemma / Qwen)
- [x] 4-bit Quantized inference
- [x] Real-time WebSocket token streaming
- [x] Local Voice input (Whisper)
- [x] Vector storage & Conversational Memory (Qdrant)
- [x] Redis state integration
- [x] Web search 4-tier fallback pipeline (DuckDuckGo Lite → DuckDuckGo Search → SearXNG → Parallel AI)
- [x] Multi-service automated orchestration
- [x] Remote frontend → local backend Ngrok workflow
- [x] Robust RAG document ingestion (PDFs via PyMuPDF → chunks → bge-small embeddings → Qdrant)
- [x] Apple Native Vision OCR (Lightning-fast screenshot ingestion directly from the clipboard via Mac neural engine)
- [x] Cross-Encoder Reranking (`bge-reranker-base`) for highly accurate context injection
- [x] ChatGPT-style UI for chat-specific file RAG context and LaTeX math rendering

**In Progress:**
- [ ] Expanded function-calling and tool integrations
- [ ] Robust deployment/build workflow

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | Next.js, React, TypeScript, Tailwind CSS |
| **Backend** | Python, FastAPI |
| **Communication** | WebSockets |
| **Local AI** | Gemma 2 (2B), Qwen |
| **Inference Framework** | Apple MLX |
| **Optimization** | 4-bit Quantization |
| **Speech-to-Text** | Whisper |
| **Vector Database** | Qdrant |
| **State / Cache** | Redis |
| **Web Search** | DuckDuckGo Lite |
| **Tunneling** | ngrok |
| **Frontend Hosting** | Vercel |
| **Orchestration** | Python (`start_project.py`) |

---
