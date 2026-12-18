# Hybrid RAG Chat

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white">
  <img alt="Streamlit" src="https://img.shields.io/badge/Streamlit-UI-FF4B4B?logo=streamlit&logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/talks%20to-FastAPI-009688?logo=fastapi&logoColor=white">
</p>

Streamlit front end for the local hybrid RAG API. Upload a PDF, watch it land in the index, and ask questions in a chat that stays on your machine.

This app does not embed or search by itself. It calls the API at `http://localhost:8000`.

## Screen

- **Sidebar.** Pick a PDF, upload it, see indexed files, delete one, or start a new chat.
- **Chat.** Ask a question. The answer appears with the chunks that supported it.
- After a successful upload the file picker clears, so the next PDF starts from an empty field.

```mermaid
flowchart LR
    UI[Streamlit] -->|POST /upload/| API[RAG API]
    UI -->|POST /documents/| API
    UI -->|DELETE /documents/id| API
    UI -->|POST /chat/| API
    API --> Qdrant[(Qdrant)]
    API --> Ollama[Ollama]
```

## Requirements

- Python 3.12
- The hybrid RAG API running on port `8000`
- Qdrant and Ollama running behind that API

## Run it

From the API project, start Qdrant, Ollama, and Uvicorn first. Then, in this folder:

```bash
python3.12 -m venv venv
source venv/bin/activate
pip install streamlit requests
streamlit run app.py
```

Open http://localhost:8501.

`BACKEND_URL` in `app.py` is `http://localhost:8000`. Change that constant if the API is on another host or port.

## How a question travels

1. The UI keeps a `session_id` for the open chat.
2. `POST /chat/` sends the question and that id.
3. The API retrieves a fresh set of chunks for this question, then asks the local model.
4. The reply and its sources are appended to the on-screen transcript.
5. **New Chat** clears the transcript and mints a new `session_id`. Indexed documents stay.

## Layout

```text
app.py    Streamlit UI: upload, document list, chat
```

## Notes

- Listing documents uses `POST /documents/`, which is what the API exposes.
- Upload accepts PDFs only. Other files are rejected by the API.
- The first question after a cold API start can be slow while the reranker and chat model load.
