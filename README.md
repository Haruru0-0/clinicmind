# ClinicMind

A RAG chatbot that answers patient questions for a **fictional** dental clinic, built with n8n, Qdrant and Gemini.

All clinic data in this repository is made up.

## How it works

- **Ingest workflow:** form upload → split text → create embeddings → save to Qdrant
- **Chat workflow:** chat message → AI Agent → search Qdrant → answer with the source file name

## Setup

You need Docker Desktop and a Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey).

```bash
docker compose up -d
```

If you already have containers named `n8n` and `qdrant`, skip this command and use them.

| Service | Address on your computer |
|---------|--------------------------|
| n8n | http://localhost:5678 |
| Qdrant dashboard | http://localhost:6333/dashboard |

In n8n, add two credentials:

- **Qdrant:** URL `http://qdrant:6333`, API key empty
- **Google Gemini (PaLM) API:** your key

## Folders

| Folder | Contents |
|--------|----------|
| `docs/` | Clinic documents to load into the bot |
| `tests/` | Questions used to check the answers |
| `workflows/` | Exported n8n workflows |

## Done when

- At least 8 of the 10 questions in `tests/questions.md` are answered correctly
- The bot says it does not know for the unrelated questions

## Keep secrets out

Never commit API keys or real patient data.
