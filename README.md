# Multilingual RAG Agent on n8n (English / தமிழ் / සිංහල)

A retrieval-augmented chat agent built in [n8n](https://n8n.io). It answers questions about your documents in the language the user asks in (English, Tamil or Sinhala), even when the answer lives in a document written in a different language.

Documents are split into chunks, embedded with a multilingual model and stored in Qdrant. A chat agent retrieves the most relevant chunks and answers only from them, so a Sinhala question can be answered from an English or Tamil document, with the source file cited. When the documents don't cover a question, the agent says it doesn't know instead of guessing.

The repo includes a Docker setup, two importable n8n workflows (ingestion and chat), a small sample knowledge base in all three languages, and a 15-question test set for checking retrieval and answer quality across languages.

## How it works

```
Ingestion (run when docs change)          Chat (always on)
--------------------------------          ------------------------------------------
Files -> split into chunks ->             Chat Trigger -> AI Agent
multilingual embeddings ->                   |- Chat model (answers in user's language)
Qdrant vector store                          |- Window buffer memory
                                             '- Qdrant retrieval tool (top 5 chunks)
```

| Piece | Choice | Why |
|---|---|---|
| Embeddings | Google Gemini `gemini-embedding-001` | Multilingual, so a Sinhala question can match an English chunk |
| Vector store | Qdrant (Docker) | Free, local, has an n8n node |
| Chat model | Google Gemini `gemini-2.5-flash` | Fast, has a free tier; swap for OpenAI/Claude in one node |
| Chunking | 800 chars, 100 overlap, recursive | Splits on paragraphs/sentences first |

## Quick start

1. **Start the stack**
   ```bash
   docker compose up -d
   ```
   n8n: http://localhost:5678 , Qdrant: http://localhost:6333/dashboard

2. **Create credentials in n8n** (Credentials menu)
   - `Google Gemini(PaLM) API` with your key from https://aistudio.google.com/apikey
   - `Qdrant API`: URL `http://qdrant:6333`, no API key needed locally

3. **Import the workflows** (Workflows -> Import from file)
   - `workflows/01-ingestion.json`
   - `workflows/02-chat-agent.json`

   Open each, and on every node showing a red credential warning, pick the credentials you created.

4. **Ingest the sample docs**: open workflow 01 and click *Execute workflow*. Check the `multilingual_docs` collection in the Qdrant dashboard.

5. **Chat**: open workflow 02, click *Open chat* and ask questions. Activate the workflow to get a public chat URL.

## Test it properly

`eval/test-questions.csv` has 15 questions (5 per language). They are built so that **most answers live in a different language than the question** (for example a Sinhala question whose answer is in the Tamil document), plus 3 out-of-scope questions that should return "I don't know".

For each question, record: correct answer? answered in the right language? cited the right source? Then tune chunk size, top-k and the system prompt.

## Using your own documents

- Drop `.txt` / `.md` files into `sample-docs/` and re-run workflow 01.
- For **PDF/DOCX**: add an *Extract From File* node after *Read docs from folder*, and change the file selector to `/files/docs/*`.
- Re-ingesting the same files adds duplicate chunks. While prototyping, delete the Qdrant collection first (Qdrant dashboard) or add a delete step.

## Swapping models

- **Free/local embeddings**: uncomment `ollama` in `docker-compose.yml`, run `docker exec -it <ollama-container> ollama pull bge-m3`, then replace the Gemini embeddings nodes with *Embeddings Ollama* (`bge-m3`). Use the same embedding model in both workflows, and re-ingest after changing it.
- **Other chat models**: replace the *Chat Model* node with OpenAI or Anthropic. If a Gemini model name is not available in your account, pick another from the node's model dropdown.

## Tips for Tamil and Sinhala

- If you change the embedding model after ingesting, delete the `multilingual_docs` collection in the Qdrant dashboard and run workflow 01 again, because vector sizes differ between models.

- Always evaluate in all three languages. Quality differs by model.
- If retrieval is weak for a language, add a step that translates the query to English before the vector search.
- Do not mix embedding models between ingestion and chat.

## Project layout

```
docker-compose.yml        n8n + Qdrant
workflows/                importable n8n workflows
sample-docs/              tiny EN/TA/SI knowledge base (fictional library)
eval/test-questions.csv   multilingual test set
.env.example              reference for the keys you will need
```

## Notes

- n8n imports can differ slightly between versions. If a node shows a parameter error after import, open it, re-select the options and save.
- Never commit API keys. `.env` is git-ignored; n8n stores credentials encrypted in its own volume.
- Set `N8N_SECURE_COOKIE=false` is only for local HTTP use; remove it when you deploy behind HTTPS.
