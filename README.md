# OutreachAI 🚀

Automated, personalized email outreach at scale using RAG (Retrieval-Augmented Generation) and Gmail API.

## 🎯 What It Does

OutreachAI helps you send 1,800+ personalized job-seeking or cold outreach emails by:
- **Retrieving company-specific context** using RAG (vector databases + embeddings)
- **Generating unique, personalized emails** for each recipient using local LLMs (Ollama)
- **Sending via Gmail API** with rate limiting, error handling, and delivery tracking
- **Logging every action** for transparency and debugging

## 🔥 Key Features

- ✅ **RAG-powered personalization** - Each email references specific company details
- ✅ **100% free to run** - Uses local LLMs (Ollama) and free Gmail API tier
- ✅ **Production-ready** - Rate limiting, error handling, retry logic, logging
- ✅ **Privacy-first** - All data stays local, no external API calls for personalization
- ✅ **Scalable** - Clean folder structure, modular design, easy to extend

## 🛠️ Tech Stack

- **Language:** Python 3.12+
- **RAG Framework:** LangChain + ChromaDB
- **Embeddings:** Sentence Transformers (all-MiniLM-L6-v2)
- **LLM:** Ollama (Llama 3.1 / Mistral) - runs locally
- **Email:** Gmail API (google-api-python-client)
- **Data:** CSV for contacts, logs for tracking

