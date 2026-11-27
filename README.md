<div align="center">

# Allied Testing · AI Assistant

**Company knowledge, one conversation away.**

A local RAG assistant that answers questions about Allied Testing using a curated Markdown knowledge base, vector search, and Ollama.

[![Selenium E2E](https://github.com/anasteyshaK/my-ai-bot-for-for-Allied-Testing/actions/workflows/selenium-e2e.yml/badge.svg)](https://github.com/anasteyshaK/my-ai-bot-for-for-Allied-Testing/actions/workflows/selenium-e2e.yml)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-pgvector-4169E1?logo=postgresql&logoColor=white)
![Ollama](https://img.shields.io/badge/LLM-Ollama-18181B)

[Overview](#what-it-does) · [Quick start](#quick-start) · [API](#api-reference) · [Testing](#testing) · [Project map](#project-map)

</div>

---

## What it does

Ask about services, quality assurance, careers, and company information through a Gradio chat interface. The backend retrieves relevant passages from PostgreSQL and supplies them to a local language model with conversation history.

| Capability | Implementation |
| --- | --- |
| Conversational UI | Gradio with follow-up question history |
| HTTP API | FastAPI with interactive OpenAPI documentation |
| Semantic retrieval | Ollama `nomic-embed-text` embeddings and pgvector cosine distance |
| Answer generation | Local Ollama `qwen3:1.7b`, prompted to use retrieved context |
| Observability | Langfuse observations for conversation answers and query embeddings |
| Browser checks | Selenium, Chrome, Selenoid, and GitHub Actions |

This is a learning and demonstration project about Allied Testing. It is not presented as an official company product.

## How it works

```mermaid
flowchart LR
    A[Markdown knowledge base] --> B[localdb.py]
    B --> C[(PostgreSQL + pgvector)]
    D[embedding.py + nomic-embed-text] -->|Populate vectors| C
    U[User] --> G[Gradio chat]
    G --> F[FastAPI]
    F --> E[Ollama query embedding]
    E --> R[Retrieve up to 5 passages]
    C --> R
    R --> L[Ollama qwen3:1.7b]
    L --> G
    F -. Optional observations .-> T[Langfuse]
```

Retrieval selects passages with cosine distance below `0.5`. If no passage matches, the API returns `404`. Retrieved context and conversation history are passed to the model; grounding is instructed by the prompt and is not a guarantee of factual accuracy.

## Quick start

### 1. Prepare the environment

Install Python 3.12, Docker with Compose, and Ollama. Start Docker and the Ollama service before continuing. Run commands from the repository root.

```bash
git clone https://github.com/anasteyshaK/my-ai-bot-for-for-Allied-Testing.git
cd my-ai-bot-for-for-Allied-Testing
python -m venv .venv
```

Activate the environment:

```powershell
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
Copy-Item .env.example .env
```

```bash
# macOS / Linux
source .venv/bin/activate
cp .env.example .env
```

```bash
python -m pip install -r requirements.txt
ollama pull nomic-embed-text
ollama pull qwen3:1.7b
```

### 2. Start and initialize PostgreSQL

```bash
docker compose -f db/docker-composer.yaml up -d
docker compose -f db/docker-composer.yaml exec postgres pg_isready -U anasteysha -d at_data_db
docker compose -f db/docker-composer.yaml cp db/init.sql postgres:/tmp/init.sql
docker compose -f db/docker-composer.yaml exec postgres psql -U anasteysha -d at_data_db -f /tmp/init.sql
```

Wait until `pg_isready` reports that PostgreSQL accepts connections before applying the schema. The schema uses 768-dimensional vectors for `nomic-embed-text`.

The current code uses local development credentials from `db/docker-composer.yaml`: database `at_data_db`, user `anasteysha`, password `abc`, port `5433`. These are demo defaults. Review credentials and exposed ports before running outside your own machine; the application has no authentication layer.

### 3. Load the knowledge base

```bash
python localdb.py
python embedding.py
```

The loader splits Markdown files into sections and inserts them into `at_data`. Run the loader once per fresh database: it does not deduplicate records. The embedding script fills missing page, title, and context vectors.

### 4. Launch the assistant

Start the API in one terminal and the UI in another, with the virtual environment active in both:

```bash
python -m uvicorn atassistantapi:app --host 127.0.0.1 --port 8080
```

```bash
python gradio_app.py
```

| Service | Address |
| --- | --- |
| Chat interface | [localhost:7860](http://localhost:7860) |
| Interactive API docs | [localhost:8080/docs](http://localhost:8080/docs) |
| PostgreSQL | `localhost:5433` |
| pgAdmin | [localhost:778](http://localhost:778) |

Gradio binds to `0.0.0.0`; consider your local network exposure. The pgAdmin demo login is `pg@pg.com` / `123`.

### Optional: enable Langfuse

Use a Langfuse project hosted separately, or the hosted service. Add its public key, secret key, and base URL to `.env`, then set `LANGFUSE_TRACING_ENABLED=true` and restart the API.

The conversational `POST /at_data/answer` records an `answer` observation and a nested `embed` observation. Traces can include questions, history, answers, and embeddings. Enable export only for data you intend to send to that project. A clone of the Langfuse source repository is not required to run this assistant.

## API reference

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/at_data/` | List stored sections and vectors |
| `GET` | `/at_data/search?query=...&limit=5` | Search section content; limit from 1 to 100 |
| `GET` | `/at_data/answer?question=...` | Ask a single question |
| `POST` | `/at_data/answer` | Ask with conversation history |
| `PUT` | `/at_data/{page_id}` | Update a section and regenerate its vectors |
| `DELETE` | `/at_data/{page_id}` | Delete a section |

For conversational requests, send a JSON array of alternating user and assistant messages, ending with the latest user question:

```json
[
  "What services does Allied Testing offer?",
  "Allied Testing provides software quality assurance and testing services.",
  "Tell me more about quality assurance."
]
```

The answer response contains `question` and `answer` fields. The current revision has no create-section endpoint or get-section-by-ID endpoint; seed content through `localdb.py`.

## Testing

### Browser smoke test

The GitHub Actions workflow builds the Gradio container, starts Selenoid, and checks that the assistant page opens in Chrome. It runs on pushes and pull requests to `main`, and can also be started manually.

Run it locally with Docker configured for Linux containers:

```bash
docker pull selenoid/chrome:128.0
docker compose -f selenoid/docker-compose.yaml up -d --build
```

Wait for Gradio on port `7860` and Selenoid on port `4444`, then set the browser-visible UI address:

```powershell
# Windows PowerShell
$env:SELENOID_URL = "http://localhost:4444/wd/hub"
$env:GRADIO_URL = "http://gradio:7860"
python -m pytest tests/seleniumtest.py::test_open_gradio_app -v
```

```bash
# macOS / Linux
SELENOID_URL=http://localhost:4444/wd/hub GRADIO_URL=http://gradio:7860 \
  python -m pytest tests/seleniumtest.py::test_open_gradio_app -v
```

```bash
docker compose -f selenoid/docker-compose.yaml down
```

This checks UI availability. The browser stack does not start PostgreSQL, Ollama, or the API and does not validate generated answers.

### API integration suite

`attest.py` contains an earlier CRUD integration suite. It requires the API, PostgreSQL, and Ollama running, and currently expects create/get-by-ID endpoints and error messages that differ from this revision. It is retained as a reference and is not part of the browser CI check; it needs updating before it can pass against the current API.

## Project map

```text
.
├── .github/workflows/selenium-e2e.yml  # Browser smoke test in GitHub Actions
├── .env.example                      # Optional Langfuse configuration
├── atassistantapi.py                  # Retrieval, generation, and data API
├── gradio_app.py                      # Chat interface and API client
├── embedding.py                       # Ollama embeddings and vector backfill
├── localdb.py                         # Markdown-to-PostgreSQL importer
├── attest.py                          # Legacy API integration tests
├── requirements.txt                   # Python dependencies
├── db/
│   ├── docker-composer.yaml           # PostgreSQL / pgvector and pgAdmin
│   └── init.sql                       # Extension and table initialization
├── files/                            # Markdown knowledge base
├── selenoid/                         # Browser and UI test infrastructure
└── tests/seleniumtest.py              # Selenium page-load check
```

Local `.env` files, database data, virtual environments, runner files, and separately cloned Langfuse sources are excluded from version control.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| UI reports the API is unavailable | Run Uvicorn on port `8080`; the UI currently uses a fixed localhost API URL |
| Database connection fails | Start the database Compose stack and check port `5433` |
| `relation "at_data" does not exist` | Apply `db/init.sql` to `at_data_db` |
| Ollama model is unavailable | Start Ollama and pull both models listed above |
| `404: No similar context found` | Load the Markdown files, generate vectors, and ask a question covered by the knowledge base |
| Langfuse export fails | Check project keys and base URL, or disable tracing in `.env` |
| Repeated passages appear | Avoid rerunning `localdb.py` against an already populated database |

## Contributing

Keep changes focused, describe their purpose in a pull request, and include the checks you ran. For knowledge-base updates, include the source and verify that the relevant section is retrieved. Never include real API keys, personal conversations, or database dumps in a commit.
