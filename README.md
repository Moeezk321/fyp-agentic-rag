# Project Proposal
**Title:** Reducing Hallucinations in E-Commerce Chatbots via Multi-Agent Retrieval-Augmented Generation (RAG)

## 1. Problem Statement
Standard Large Language Models (LLMs) used in e-commerce customer support often hallucinate—producing fabricated product specifications, outdated stock information, or incorrect pricing. Relying on a single static knowledge base also forces frequent re-indexing as store content changes, which lowers trust and hurts user experience.

## 2. Proposed Solution
This project implements a Multi-Agent Retrieval-Augmented Generation (RAG) chatbot that grounds responses in both pre-indexed semantic data and live store pages without retraining the base model.

## 3. Core Architecture & Agents
- **Web Agent:** Crawls target store pages on demand using `httpx`, `asyncio`, and `BeautifulSoup4` to extract clean live text.
- **Vector DB Agent:** Retrieves structured historical context from Pinecone using OpenAI embeddings (`text-embedding-3-small`).
- **Manager Agent:** Coordinates both agents concurrently via `asyncio.gather` and synthesizes their outputs using `GPT-5.6 Luna` into a single accurate response.

## 4. Interface & Evaluation Scope
- **Frontend:** A web-based chat interface built with Streamlit maintaining session conversation history.
- **Verification:** Evaluation against ground-truth QA data using BERT semantic similarity scoring and human quality review.
- **Constraints:** English text-based interaction, environment-variable API key handling, and no specific storefront hardcoded into the documentation.
