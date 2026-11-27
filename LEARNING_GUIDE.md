# Learning Guide: Autonomous Web Research Agent

This guide explains the ideas used in this project and how the pieces work together. Read it alongside `backend.py` and `index.html`.

## 1. What the application does

You enter a question in a web page. The page sends it to a Python API. The API asks a Gemini model to research the question and gives the model a Python web-search function it can call. The model uses search results to write a Markdown report. The API returns that report and a list of visible actions, and the page displays both.

```mermaid
flowchart LR
    U[Person enters a topic] --> H[HTML form]
    H -->|POST JSON| A[FastAPI /research]
    A --> G[Gemini model]
    G -->|chooses to search| W[Python web_search tool]
    W --> D[DDGS web search]
    D -->|titles, links, snippets| W
    W --> G
    G -->|Markdown report| A
    A -->|JSON: summary and steps| H
    H --> R[Rendered report and activity log]
```

## 2. Project files

- `backend.py` contains the FastAPI app, request and response schemas, Gemini call, search tool, and health endpoint.
- `index.html` contains the entire browser interface, styling, and JavaScript.
- `requirements.txt` lists Python packages that `pip` installs.
- `.env.example` is a safe template showing which environment variable to configure.
- `.env` stores your real local API key. It is ignored by Git and should never be committed.
- `.gitignore` tells Git which local files, secrets, and generated files to leave out of commits.
- `README.md` has the short setup steps. This learning guide provides the longer explanation.

## 3. Backend concepts

### FastAPI and an API endpoint

FastAPI is a Python framework for building web APIs. An API endpoint is a URL and HTTP method that perform an operation. This project defines:

- `POST /research` accepts a topic and returns a report.
- `GET /health` returns `{ "status": "ok" }` so you can check whether the server is running.

The FastAPI object is named `app`. That is why the server command is `uvicorn backend:app --reload`: `backend` is the Python file and `app` is the object inside it. `--reload` restarts the server after code changes and is intended for local development.

### HTTP, JSON, and request/response

HTTP is the protocol the browser uses to communicate with the backend. The browser sends a `POST` request containing JSON:

```json
{"topic": "How do heat pumps work?"}
```

The backend replies with JSON shaped like this:

```json
{
  "summary": "## How heat pumps work\n...",
  "steps": ["Analyzed topic: ...", "Searched for: ...", "Synthesizing final report..."]
}
```

JSON is a common format for exchanging structured data. `summary` is a string; `steps` is a list of strings.

### Pydantic models and input validation

`ResearchRequest` and `ResearchResponse` inherit from Pydantic's `BaseModel`. They describe the expected data shape. `Field` limits the topic to 2–500 characters. FastAPI uses the request model to parse and validate incoming JSON and uses the response model to document and shape successful responses.

The endpoint also trims surrounding spaces and gives an understandable error when the topic is too short.

### CORS

Browsers apply Cross-Origin Resource Sharing rules, or CORS, to requests between different origins. A page opened as a local file and an API served from `127.0.0.1:8000` are treated as different origins. The CORS middleware allows the browser to call this API.

This example allows every origin (`allow_origins=["*"]`) to make local learning easy. For a deployed application, restrict allowed origins to the address of your own frontend. Do not treat this demo's CORS configuration as access control.

### The Python search tool

`web_search(query)` is a normal Python function. It uses `DDGS().text(...)` to search and returns up to four results with a title, URL, and snippet. It formats those results as text so the model can read them.

The maintained DuckDuckGo search package is named `ddgs` and is imported as `from ddgs import DDGS`. `duckduckgo-search` is also listed in `requirements.txt` to match the original project requirement; the code uses the maintained package name.

Search can fail because of network or search provider issues. The function catches those errors and returns a readable message to the model. Search snippets help guide a summary, but this project does not download and inspect every linked page.

### Gemini and tool/function calling

Gemini is the language model used to decide what research is needed and write the report. In `GenerateContentConfig`, the backend passes `tracked_web_search` in `tools`. The Google Gen AI SDK can expose that Python function to the model. The model may request a search; the SDK calls the function and sends the result back to the model so it can continue.

This is called **tool calling** or **function calling**. The model chooses when to use a tool, but the tool code itself runs on the backend. The instructions in the prompt ask it to search for current or detailed claims and cite source URLs.

The activity list records observable actions, such as a search query, a retry, or a model fallback. It does not show private internal reasoning. The backend appends a final synthesis step after Gemini returns.

### Prompt and synthesis

The prompt is the instruction and topic sent to the model. It asks for a beginner-friendly Markdown report, linked sources, and careful handling of uncertainty. A prompt guides the model but cannot guarantee that every claim is correct, so source links should be checked.

The model's final report is Markdown text. Markdown uses simple symbols for structure, for example `## Heading`, `- list item`, and `[link text](https://example.com)`.

### API key and environment variables

An API key identifies and authorizes your application to use the Gemini service. It is a secret, so the backend reads `GEMINI_API_KEY` from the process environment instead of placing the key in source code.

`python-dotenv` loads variables from a local `.env` file when the backend starts. Copy `.env.example` to `.env` and place your real key in `.env`. Never paste a real key into `backend.py`, `index.html`, or a Git commit. If a key is accidentally committed or shared, revoke it and create a replacement.

### Retries and fallback model

External services can be temporarily busy. The backend retries Gemini once for `429` (rate limit) or `503` (temporary unavailability), waiting briefly between attempts. If the primary model `gemini-3.8-flash` is still busy, it tries `gemini-3.1-flash-lite` as a fallback. Other errors are returned as API errors instead of silently being treated as capacity problems.

A fallback is only an attempt: model availability, account access, and quotas can still prevent a response. The browser shows the message returned by the API.

### Blocking work and the thread pool

The endpoint is declared with `async def`, allowing FastAPI to handle other requests while it waits. The Gemini SDK and DDGS calls used here are synchronous, meaning they block the Python thread while waiting for a result. `run_in_threadpool` runs `_research` in a worker thread so that this blocking work does not hold up the async event loop.

## 4. Frontend concepts

### HTML structure

HTML describes the page's content and controls. The form contains a topic textarea and submit button. Separate sections hold the activity log, error message, and report. Labels and `aria` attributes help assistive technologies understand the interface.

### CSS and Tailwind CSS

CSS controls appearance and layout. Tailwind CSS is a utility-class library: classes such as `rounded-xl`, `text-slate-600`, and `sm:flex-row` apply styling directly to HTML elements. The Tailwind CDN lets this single-file demo use Tailwind without a build step. A few custom CSS rules style the Markdown report.

### JavaScript and the DOM

JavaScript makes the page interactive. The DOM (Document Object Model) is the browser's in-memory representation of the HTML page. `document.querySelector` finds elements, and methods such as `classList.toggle`, `textContent`, and `append` update what the user sees.

When the form is submitted, the handler prevents a full page reload, reads the topic, clears old output, and shows the loading state. `try`, `catch`, and `finally` handle success and failure while ensuring the button becomes usable again.

### Fetch and asynchronous JavaScript

`fetch` sends the HTTP request to FastAPI. It returns a Promise because network communication takes time. `async` and `await` let the code wait for the response without freezing the browser. The code checks `response.ok` so an API error is shown as an error rather than mistaken for a report.

While the request is in flight, the button is disabled and a spinner is displayed. This gives feedback and prevents accidental duplicate submissions.

### Rendering Markdown safely

`marked.js` converts the Markdown string into HTML so headings, lists, and source links display correctly. Because generated Markdown can contain HTML, the page passes the result through DOMPurify before inserting it into the page. Sanitizing helps prevent unsafe markup from running in the browser.

The activity log uses `textContent` for agent-supplied text, which displays text without interpreting it as HTML.

### CDN scripts

Tailwind, marked, and DOMPurify are loaded from content delivery networks (CDNs). A CDN serves shared files over the internet, avoiding local installation in this small example. The page needs internet access for these libraries. Production projects often pin versions and bundle assets locally for reliability and tighter control.

## 5. A request from start to finish

1. You type a topic and click **Start Research**.
2. JavaScript validates that the trimmed input is not empty, displays a loading state, and calls `POST /research` with JSON.
3. FastAPI and Pydantic validate the request body.
4. The backend loads the Gemini key, creates a Gemini client, and sends the prompt and search tool.
5. Gemini may call `tracked_web_search`; that function logs the query and calls `web_search`.
6. DDGS returns search result titles, URLs, and snippets. The tool sends them to Gemini.
7. Gemini writes the report. If the model is overloaded, the backend retries and can switch to the fallback model.
8. FastAPI returns `summary` and `steps` as JSON.
9. JavaScript displays the steps, converts Markdown to HTML, sanitizes it, and shows the report.

## 6. Running and learning from the code

1. Create and activate a Python virtual environment: `python -m venv .venv`.
2. Install packages: `pip install -r requirements.txt`.
3. Copy `.env.example` to `.env` and add your Gemini API key.
4. Start the server: `uvicorn backend:app --reload`.
5. Open `index.html` in a browser and submit a topic.
6. Open `http://127.0.0.1:8000/docs` to explore FastAPI's interactive API documentation. Try `GET /health` there before running a full research request.

For practice, change the prompt wording, inspect the JSON response in the browser's developer tools, or adjust the number of search results. Keep secrets out of code and commits.

## 7. Important limitations

- The search tool returns a few search snippets. It does not verify a claim by reading multiple full source pages.
- Search results and AI-generated writing can be outdated or incorrect. Follow source links, especially for important decisions.
- Searches can fail or return no useful results. Gemini may still produce a limited response based on its existing knowledge.
- Wildcard CORS and a local API key file are suitable for a learning project, not a complete production security setup.
- The API key should only be used on the backend. Never put it in browser JavaScript, where visitors could read it.

## 8. Quick glossary

| Term | Meaning in this project |
| --- | --- |
| API | A defined way for software to communicate; here the browser calls FastAPI. |
| Endpoint | A particular API address and method, such as `POST /research`. |
| Backend | Server-side Python code that validates requests, searches, and calls Gemini. |
| Frontend | The HTML, CSS, and JavaScript that run in your browser. |
| JSON | The structured format used for the request and response. |
| Model | The Gemini AI service that interprets the topic and writes a report. |
| Tool calling | A model asking the application to run a function, such as a web search. |
| Environment variable | A named setting outside source code, used here to hold the API key. |
| CORS | Browser rules that control requests between different website origins. |
| CDN | A network service that delivers frontend libraries such as Tailwind. |
| Sanitization | Removing unsafe HTML before displaying generated content. |
| Retry | Repeating a failed service request when the failure may be temporary. |
