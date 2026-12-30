# Software Design Document (SDD)
**Project Title:** Reducing Hallucinations in E-Commerce Chatbots via Multi-Agent Retrieval-Augmented Generation (RAG)

## 1. Introduction
This SDD outlines the architecture and module design for our multi-agent RAG e-commerce support chatbot, built to reduce hallucinations and outdated answers without retraining the base model.

## 2. System Architecture
The system uses a hierarchical multi-agent setup coordinated asynchronously via `asyncio.gather`. A central **Manager Agent** receives the customer query from the Streamlit UI, sends it concurrently to the **Web Agent** and **Vector DB Agent**, and synthesizes their outputs into one final response.
![Multi-Agent RAG Architecture](architecture.jpeg)
## 3. Agents and Modules
- **Manager Agent (`GPT-5.6 Luna`):** Synthesizes and summarizes the final answer from both sub-agents' responses.
- **Web Agent (`GPT-5.6 Luna`):** Decides whether live crawling is needed; if yes, uses `httpx`, `asyncio`, and `BeautifulSoup4` on approved store URLs to extract clean text.
- **Vector DB Agent (`GPT-5.6 Luna`):** Generates query embeddings with `text-embedding-3-small`, retrieves relevant FAQ context from Pinecone, and produces a grounded answer.
- **Frontend UI (Streamlit):** Handles user chat input, displays loading state, and maintains session conversation history.

## 4. Data, Security, and Evaluation
- **Embeddings & Vector DB:** FAQ embeddings are stored in Pinecone to avoid recomputing vectors on every query.
- **Security:** API keys are loaded through environment variables (`os`) and never hardcoded.
- **Evaluation:** Query-response logs can be exported to JSON for BERT semantic similarity checks and human review.
