# Enterprise IT Support AI Agent

A portfolio project for building an AI-assisted IT support and
troubleshooting system using a retrieval-augmented generation (RAG)
architecture, semantic search, and tool calling. The project is being
developed locally first, with a planned path to Azure-based services.

> **Project status:** In development. The current implementation
> includes a FastAPI support API, a JSON troubleshooting knowledge base,
> keyword-based retrieval, and a successfully tested local
> sentence-embedding model. Semantic retrieval is the next integration
> milestone. An LLM-powered diagnosis and tool-calling workflow have not
> yet been implemented.

## Project objectives

The goal is to build an IT support assistant that can:

-   Accept IT incidents and troubleshooting questions through an API.
-   Retrieve relevant information from a structured troubleshooting
    knowledge base.
-   Use semantic search to find relevant records even when users
    describe an issue in different words.
-   Generate grounded troubleshooting guidance using retrieved
    knowledge.
-   Support controlled tool calling for approved diagnostic tasks.
-   Evolve from local development to an Azure-based architecture.

## Current capabilities

-   **FastAPI API:** A local API with home, health-check, and
    support-request endpoints.
-   **Structured knowledge base:** JSON troubleshooting content,
    currently including a SQL Server Error 18452 record.
-   **Keyword retrieval:** Searches relevant fields in knowledge records
    and ranks matching results.
-   **Local embeddings:** Sentence Transformers with `all-MiniLM-L6-v2`
    has been installed and tested.
-   **Embedding similarity test:** Three example sentences produced
    384-dimensional embeddings. The SQL Server login and Windows
    authentication descriptions had a cosine similarity score of 0.5717,
    compared with 0.1361 between the SQL Server login and printer
    examples.

## Technology stack

  ------------------------------------------------------------------------------
  Area                                Technology
  ----------------------------------- ------------------------------------------
  Language                            Python

  API framework                       FastAPI

  Data validation                     Pydantic

  Knowledge storage                   JSON

  Keyword retrieval                   Custom Python retriever

  Embeddings                          Sentence Transformers

  Local embedding model               `sentence-transformers/all-MiniLM-L6-v2`

  API testing                         Swagger UI / OpenAPI

  Development environment             Windows, VS Code, Python virtual
                                      environment

  Planned cloud platform              Microsoft Azure
  ------------------------------------------------------------------------------

## Repository structure

The project is evolving. The current working structure is approximately:

``` text
Project5-ITSupportAgent/
├── app/
│   ├── api/
│   ├── core/
│   ├── rag/
│   ├── tools/
│   ├── knowledge_retriever.py
│   ├── test_retriever.py
│   └── test_embeddings.py
├── data/
│   └── sql_server_troubleshooting.json
├── docs/
├── main.py
├── requirements.txt
└── .gitignore
```

Some folders are being prepared for upcoming implementation stages.

## Getting started

### 1. Clone the repository

``` bash
git clone https://github.com/<your-github-username>/azure-enterprise-it-support-agent.git
cd azure-enterprise-it-support-agent
```

### 2. Create and activate a virtual environment

On Windows PowerShell:

``` powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

If `requirements.txt` contains the current project dependencies:

``` powershell
python -m pip install -r requirements.txt
```

The local embedding library can be installed with:

``` powershell
python -m pip install -U sentence-transformers
```

### 4. Run the API

From the project root:

``` powershell
python -m uvicorn main:app --reload
```

Open the interactive API documentation:

-   API documentation: http://127.0.0.1:8000/docs
-   ReDoc: http://127.0.0.1:8000/redoc

### 5. Run the retrieval tests

From the project root:

``` powershell
python -m app.test_retriever
python -m app.test_embeddings
```

The first execution of the embedding test downloads the
`all-MiniLM-L6-v2` model. Later executions normally use the locally
cached model.

## Example support request

Send a `POST` request to `/support`:

``` json
{
  "issue": "SQL Server login failed with error 18452",
  "system": "SQL Server",
  "priority": "High"
}
```

The current API can retrieve the matching SQL Server troubleshooting
record and return its possible causes, diagnostic steps, resolution
steps, verification steps, and security notes.

## Roadmap

-   [x] Create the FastAPI application and support-request model.
-   [x] Create a structured JSON troubleshooting knowledge base.
-   [x] Implement and test keyword-based knowledge retrieval.
-   [x] Install and test the local Sentence Transformers embedding
    model.
-   [ ] Integrate semantic search into the knowledge retriever.
-   [ ] Add similarity thresholds and retrieval evaluation tests.
-   [ ] Expand the knowledge base with additional IT incidents and
    systems.
-   [ ] Implement an LLM layer that generates answers grounded in
    retrieved records.
-   [ ] Add controlled tool calling for approved diagnostic workflows.
-   [ ] Add automated tests, logging, and error handling.
-   [ ] Design the Azure deployment architecture.
-   [ ] Evaluate Azure-based embedding and AI services as a configurable
    alternative to local models.
-   [ ] Document security, identity, monitoring, and deployment
    practices.

## Development and security notes

-   This project is currently being developed and tested locally.
-   Azure resources are not required to run the current implementation.
-   Do not commit passwords, API keys, access tokens, connection
    strings, private configuration files, or real organizational support
    records.
-   Use synthetic or sanitized troubleshooting examples in the public
    repository.
-   Diagnostic tools should be read-only by default. Any action that
    changes a system should require appropriate authorization and
    safeguards.
-   The project is a learning and portfolio application, not a
    production-ready enterprise support service.

## Contributing

This is currently a personal learning and portfolio project.
Suggestions, issue reports, and constructive feedback are welcome.

## License

No license has been selected yet. Unless a license is added to this
repository, standard copyright restrictions apply and others do not
automatically receive permission to reuse, modify, or distribute the
code.
