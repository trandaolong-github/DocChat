# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

DocChat is a local-first RAG (Retrieval-Augmented Generation) chatbot that lets users chat with their documents. It runs entirely on-machine using Ollama for LLM inference and ChromaDB for vector storage — no external AI APIs required. Supported document types: PDF, DOCX, TXT, MD.

## Commands

### Setup
```bash
make env        # Create virtualenv and install dependencies
```

### Running the app (both services must run simultaneously)
```bash
make be         # Start FastAPI backend on port 8000
make fe         # Start Streamlit frontend
```

### Dependency management
```bash
pip-compile requirements.in  # Regenerate requirements.txt after editing requirements.in
```

There is no test suite or linter configured.

## Architecture

The app is split into two independent processes:

**Backend** (`src/rag_api/`) — FastAPI app started via `fastapi run src/rag_api/main.py` from the project root. Python package imports use the `src.rag_api.*` namespace.

**Frontend** (`src/rag_fe/`) — Streamlit app started via `streamlit run src/rag_fe/main.py`. Because Streamlit adds the script's directory to `sys.path`, the frontend uses bare imports (`from server_communication import ...`, `from const import ...`) rather than package-relative ones.

### RAG Pipeline (`src/rag_api/rag_core.py`)

1. **Ingest**: Uploaded files are saved to `./uploaded_docs/`, loaded by a format-specific LangChain loader, split into 512-token chunks (100-token overlap), embedded via `mxbai-embed-large:latest` (Ollama), and stored in ChromaDB at `./database/`.
2. **Query**: `RetrievalQA` fetches the top-10 most relevant chunks, passes them with a strict context-only system prompt to the user-selected Ollama model, and returns the answer plus source file names.
3. **Model cache**: `LLM_QA_MAPPING` (module-level dict) caches one `RetrievalQA` instance per model name for the lifetime of the backend process.

### Key Configuration

`src/rag_api/const.py` — backend constants:
- `EMBEDDINGS_MODEL = "mxbai-embed-large:latest"` (must be pulled separately via `ollama pull mxbai-embed-large:latest`)
- `OLLAMA_HOST` / `OLLAMA_PORT` — configurable via env vars, default `localhost:11434`
- `DB_DIR = "./database"` / `DOC_DIR = "./uploaded_docs"` — paths relative to CWD where backend is launched

`src/rag_fe/const.py` — frontend constants:
- All five backend URLs are configurable via env vars (e.g. `CHATBOT_URL_ASK`), defaulting to `http://localhost:8000/*`. Override these for remote deployments (e.g. ngrok + Streamlit Cloud).

### API Endpoints

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/available_models` | Lists Ollama models (excludes the embeddings model) |
| GET | `/uploaded_files` | Lists files in `uploaded_docs/` |
| POST | `/ingest_data` | Uploads and embeds a document |
| POST | `/remove_data` | Removes a document and its ChromaDB chunks |
| POST | `/agent` | Queries the RAG pipeline |

### Notable Gotcha

`remove_file_from_chromadb` in `rag_core.py` instantiates a fresh local `Chroma` object rather than using the module-level `db`. This is intentional to avoid stale collection state, but means after deletion the module-level `retriever` won't reflect the change until the backend restarts.
