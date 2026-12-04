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

If you already have containers named `n8n` and `qdrant`, skip this command and use them. They must share a Docker network, or n8n cannot find `qdrant`:

```bash
docker network create ai-net
docker network connect ai-net n8n
docker network connect ai-net qdrant
```

| Service | Address on your computer |
|---------|--------------------------|
| n8n | http://localhost:5678 |
| Qdrant dashboard | http://localhost:6333/dashboard |

Then, in n8n:

1. Create your owner account.
2. Add two credentials:
   - **Qdrant:** URL `http://qdrant:6333`, API key empty
   - **Google Gemini (PaLM) API:** your key
3. For each file in `workflows/`, create a new workflow and choose **Import from File** in its menu.
4. In both workflows, select your credentials on the Qdrant and Gemini nodes, then save.
5. Open **ClinicMind - Ingest documents**, click **Execute workflow** and upload `docs/clinic-info.md`.
6. Open **ClinicMind - Chat** and click **Open chat**.

Uploading the same file twice duplicates its chunks. Before uploading it again, delete the `clinic_docs` collection in the Qdrant dashboard.

If a chat request hangs, the Gemini model may be busy or unavailable to your key. Try again later or pick another model in the **Gemini chat model** node.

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
