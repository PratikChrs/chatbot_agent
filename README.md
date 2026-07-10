# LangGraph PDF Chatbot (Streamlit)

A multi-tool chatbot built with LangGraph + Streamlit. It can answer questions
about an uploaded PDF (RAG), search the web, and do basic calculations.

## Requirements

- Python 3.10+
- A Gemini API key from Google AI Studio

## 1. Clone / download the project

Make sure you have these files in one folder:

```
your-project/
├── langraph_rag_backend.py
├── streamlit_rag_frontend.py
├── requirements.txt
└── .env              ← you will create this in step 3
```

## 2. Set up a virtual environment and install dependencies

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate

pip install -r requirements.txt
```

## 3. Add your Gemini API key

Get a free key from Google AI Studio: https://aistudio.google.com/apikey

Create a file named **`.env`** in the project root (same folder as
`langraph_rag_backend.py`) and add this line, replacing the placeholder
with your own key:

```
GOOGLE_API_KEY=your-gemini-api-key-here
```

The backend loads this automatically via `python-dotenv` — you don't need
to edit any Python code. Never commit this `.env` file to GitHub or share
it with anyone; treat the key like a password.

## 4. Run the app

```bash
streamlit run streamlit_rag_frontend.py
```

This opens the app in your browser, usually at `http://localhost:8501`.

## Using the app

- Use the sidebar to start a **New Chat** or upload a **PDF** for the
  current chat thread.
- Once a PDF is indexed, ask questions about it in the chat box — the
  assistant will use the `rag_tool` to pull relevant context from it.
- The assistant can also do web searches and basic arithmetic when helpful.
- Past conversations are listed in the sidebar and can be reopened.

## Notes

- Chat history is stored locally in `chatbot.db` (SQLite), created
  automatically on first run.
- Uploaded PDFs are indexed in memory for the running session — if you
  restart the app, you'll need to re-upload PDFs to ask questions about
  them again, even though the chat history itself is preserved.
