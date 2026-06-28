\# 🤖 Local RAG Chatbot with n8n + Ollama + Qdrant



A fully \*\*local, no-code RAG (Retrieval-Augmented Generation) chatbot\*\* built with n8n, Ollama, and Qdrant. Ask questions about your own documents — no cloud APIs, no data leaving your machine, completely free to run.



!\[Stack](https://img.shields.io/badge/n8n-workflow-orange) !\[Ollama](https://img.shields.io/badge/Ollama-llama3.2-blue) !\[Qdrant](https://img.shields.io/badge/Qdrant-vector--db-red) !\[Docker](https://img.shields.io/badge/Docker-compose-blue)



\---



\## ✨ Features



\- 📄 Upload any PDF and chat with it instantly

\- 🧠 Powered by Llama 3.2 running locally via Ollama

\- 🔍 Semantic search using nomic-embed-text embeddings

\- 💾 Vector storage with Qdrant

\- 🔒 100% local — your data never leaves your machine

\- 🆓 Completely free — no API costs



\---



\## 🏗️ Architecture



```

User Question

&#x20;    ↓

n8n Chat Trigger

&#x20;    ↓

AI Agent (Llama 3.2)

&#x20;    ↓

Qdrant Vector Store (semantic search)

&#x20;    ↓

Retrieved document chunks + question → Llama 3.2

&#x20;    ↓

Answer grounded in your document

```



\---



\## 🛠️ Tech Stack



| Component | Tool |

|---|---|

| Workflow Automation | n8n |

| LLM | Ollama + Llama 3.2 |

| Embeddings | Ollama + nomic-embed-text |

| Vector Database | Qdrant |

| Containerization | Docker Compose |



\---



\## ⚙️ Prerequisites



\- \[Docker Desktop](https://www.docker.com/products/docker-desktop)

\- \[Ollama](https://ollama.com)

\- 8GB RAM recommended

\- Windows, Mac, or Linux



\---



\## 🚀 Quick Start



\### 1. Clone the repository

```bash

git clone https://github.com/yourusername/rag-chatbot.git

cd rag-chatbot

```



\### 2. Pull required Ollama models

```bash

ollama pull llama3.2

ollama pull nomic-embed-text

```



\### 3. Start the services

```bash

docker-compose up -d

```



\### 4. Open n8n

Go to `http://127.0.0.1:5678` and create an account.



\### 5. Import workflows

\- Go to \*\*Workflows\*\* → \*\*Import\*\*

\- Import `rag-chatbot.json`

\- Import `document-ingestion.json`



\### 6. Add your PDF

```bash

docker exec rag-chatbot-n8n-1 mkdir -p /home/node/.n8n-files

docker cp "your-document.pdf" rag-chatbot-n8n-1:/home/node/.n8n-files/document.pdf

```



\### 7. Run Document Ingestion

Open the \*\*Document Ingestion\*\* workflow in n8n and click \*\*Execute workflow\*\*.



\### 8. Chat!

Open the \*\*rag-chatbot\*\* workflow and click \*\*Open chat\*\*. Ask anything about your document.



\---



\## 📁 Project Structure



```

rag-chatbot/

├── docker-compose.yml        # Docker services config

├── rag-chatbot.json          # n8n chat workflow

├── document-ingestion.json   # n8n ingestion workflow

└── README.md

```



\---



\## 🔧 Troubleshooting



\*\*localhost not working?\*\* Use `http://127.0.0.1:5678` instead.



\*\*Docker not starting?\*\* Make sure Docker Desktop shows "Engine Running" before running commands.



\*\*Slow responses?\*\* Normal for local LLMs. Llama 3.2 runs on your CPU — response time depends on your hardware.



\---



\## 🙌 Credits



Built with \[n8n](https://n8n.io), \[Ollama](https://ollama.com), and \[Qdrant](https://qdrant.tech).



\---



\## 📄 License



MIT License — free to use, modify, and distribute.

