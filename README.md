# PDF RAG API

A backend application that uses Retrieval-Augmented Generation (RAG) to answer questions from PDF documents. Built with FastAPI, LangChain, OpenAI and Qdrant, it retrieves relevant document chunks and generates context-based responses.

This is an educational project developed while learning Generative AI with FastAPI.

## Features

- PDF loading and text chunking
- Semantic document search using OpenAI embeddings
- Vector storage and retrieval using Qdrant
- Context-based answers using OpenAI's chat completion API
- REST API with interactive Swagger documentation

## Tech Stack

- Python 3.13
- FastAPI and Uvicorn
- LangChain
- OpenAI (`text-embedding-3-large` for embeddings)
- Qdrant
- Docker Compose

## Architecture

```text
PDF → Text extraction → Chunking → OpenAI embeddings → Qdrant
                                                        ↓
Question → Semantic search → Retrieved context → OpenAI LLM → Answer
```

## Project Structure

```text
rag/
├── app/
│   ├── data/           # Add your own sample.pdf here
│   ├── routes/
│   │   └── query.py
│   ├── index.py        # PDF indexing pipeline
│   └── main.py         # FastAPI application
├── .env.example
├── .gitignore
├── docker-compose.yml
├── requirements.txt
└── README.md
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/hetansh13207/pdf-rag-api.git
cd pdf-rag-api
```

### 2. Set up the environment

Install Python 3.13 and Docker with Docker Compose. Create a virtual environment:

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

On macOS or Linux, activate it with `source venv/bin/activate` instead.

### 3. Configure the API key

Copy `.env.example` to a root-level `.env` and set your own OpenAI API key:

```env
OPENAI_API_KEY=your_openai_api_key_here
```

Never commit `.env` to GitHub. OpenAI API usage may incur charges.

### 4. Start Qdrant

Start Docker, then run:

```bash
docker compose up -d
```

Qdrant is available locally at `http://localhost:6333`.

### 5. Index a PDF

Create the `app/data/` directory if it is missing and add your own PDF as `sample.pdf`.

```bash
python app/index.py
```

This loads, splits and embeds the PDF, storing the vectors in the `sample_collection` Qdrant collection.

### 6. Run the API

```bash
python -m uvicorn main:app --app-dir app --reload
```

Open http://127.0.0.1:8000/docs to test the API.

## API Endpoint

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/query/` | Answers a question using retrieved PDF context |

Use Swagger UI to provide the `question` query parameter, for example: `What is software engineering?`. The response contains the question and the generated answer.

The chat model is configured in `app/routes/query.py`. If the configured model is not available to your OpenAI account, select a supported chat-completion model before running the API.

## Stop the Project

Stop Uvicorn with Ctrl+C and then stop Qdrant:

```bash
docker compose stop
```

To remove the Qdrant container, use `docker compose down`. The supplied Compose configuration has no explicit persistent volume; re-index the PDF if the collection is lost.

## Notes

- The sample PDF is not included. Use a document you are authorized to process.
- Relevant document text is sent to OpenAI for embedding and answer generation.
- This project is intended for local learning and experimentation, not public production deployment.
