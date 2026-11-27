# Autonomous Web Research & Summarizer Agent

A small learning project: a FastAPI backend gives Gemini 3.8 Flash a DuckDuckGo search tool, then returns a Markdown report and an activity log. The frontend is a single HTML file styled with Tailwind CSS.

The requested `duckduckgo-search` package is listed for compatibility; its maintained successor is `ddgs`, which is the package used by the backend import.

## Setup and run

1. **Install Python dependencies.** Open a terminal in this folder and run `python -m venv .venv`, activate the environment, then run `pip install -r requirements.txt`.
2. **Add your Gemini API key.** Copy `.env.example` to `.env` and replace `your_api_key_here` with your key. Keep `.env` private.
3. **Start the backend.** Run `uvicorn backend:app --reload` from this folder. The API will be available at `http://127.0.0.1:8000`.
4. **Open the frontend.** Open `index.html` in your browser, enter a topic, and select **Start Research**. The page sends requests to the local backend.

## How it works

- `POST /research` accepts JSON such as `{"topic":"How do heat pumps work?"}`.
- Gemini 3.8 Flash can invoke the Python `web_search` tool when it needs sources. If it is overloaded or rate-limited, the backend retries and then tries Gemini 3.1 Flash-Lite. Each tool call and fallback action is listed in `steps`.
- The response contains `summary` (Markdown) and `steps` (visible agent actions). The frontend renders the Markdown with marked.js.
- `GET /health` is a small endpoint for checking that the API is running.

Search results and generated reports can contain mistakes. Follow the linked sources when checking important details.
