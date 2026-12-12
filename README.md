# AI RAG Chatbot with n8n & Google Gemini

A Retrieval-Augmented Generation (RAG) conversational assistant built in **n8n** (self-hosted on **Docker**) using **Google Gemini** (`models/gemini-3.5-flash` for chat and Google Gemini Embeddings for vectorization), **Simple Vector Store** (`vector_store_key`), and **Simple Memory**.

The workflow separates knowledge base ingestion from live chat retrieval so custom documents can be embedded and queried reliably.

## Architecture Overview

This workflow contains two connected pipelines inside a single n8n instance sharing the in-memory vector store key `vector_store_key`:

```text
[Ingestion Pipeline]
When clicking ‘Execute workflow’
  └── Code in JavaScript
        └── Simple Vector Store1 (mode: insert, key: vector_store_key)
              ├── Default Data Loader (ai_document)
              └── Embeddings Google Gemini1 (ai_embedding)

[Chat & Retrieval Pipeline]
When chat message received
  └── AI Agent
        ├── Google Gemini Chat Model (ai_languageModel: models/gemini-3.5-flash)
        ├── Simple Memory (ai_memory)
        └── Answer questions with a vector store (ai_tool)
              ├── Simple Vector Store (ai_vectorStore, key: vector_store_key)
              ├── Embeddings Google Gemini (ai_embedding)
              └── Google Gemini Chat Model1 (ai_languageModel: models/gemini-3.5-flash)
```

## Workflow Nodes & Components

- **Chat Trigger (`When chat message received`):** Starts the conversational workflow when a user sends a chat message.
- **AI Agent:** Orchestrates responses, multi-turn conversation history, and vector store tool calls.
- **Google Gemini Chat Model & Google Gemini Chat Model1:** Powered by `models/gemini-3.5-flash` for agent reasoning and vector-store question answering.
- **Simple Memory:** Maintains conversation context across turns.
- **Answer questions with a vector store:** Exposes vector search as a tool to the AI Agent.
- **Simple Vector Store & Simple Vector Store1:** In-memory vector store nodes linked via `vector_store_key` (`Simple Vector Store1` inserts documents; `Simple Vector Store` retrieves them).
- **Manual Trigger (`When clicking ‘Execute workflow’`):** Runs the data ingestion pipeline on demand.
- **Code in JavaScript:** Provides structured JSON/text records for ingestion.
- **Default Data Loader:** Loads incoming items as documents for embedding.
- **Embeddings Google Gemini & Embeddings Google Gemini1:** Generates embeddings using Google Gemini credentials.

## Setup & Usage

1. **Start n8n (Docker):** Run your n8n instance via Docker and open the Workflow Editor.
2. **Import Workflow:** Import `AI RAG Chatbot.json` into n8n.
3. **Configure Credentials:** Connect your **Google Gemini (PaLM) Api account** credential to the Gemini Chat Model and Embeddings nodes.
4. **Ingest Knowledge Base:** Select **When clicking ‘Execute workflow’** and run the ingestion branch (`Code in JavaScript` → `Simple Vector Store1`) to populate `vector_store_key`.
5. **Chat & Verify:** Open the n8n chat interface (**When chat message received**) and ask questions based on your loaded knowledge base (e.g., support hours and refund policy).

## Notes & Limitations

- **In-Memory Storage:** `Simple Vector Store` stores embeddings in memory (`vector_store_key`). If n8n restarts or memory resets, run the ingestion trigger again before chatting.
- **Sample Payload:** The `Code in JavaScript` node includes sample support and refund policy data (`Prince Automation Labs`)—replace it with your own data source or expand the ingestion flow as needed.
