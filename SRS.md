# Software Requirements Specification (SRS)
**Project Title:**
Reducing Hallucinations in E-Commerce Chatbots via Multi-Agent Retrieval-Augmented Generation (RAG)

---

## 1. Introduction

### 1.1 Purpose
This Software Requirements Specification (SRS) defines the functional and non-functional requirements for an AI-powered e-commerce customer support chatbot built on a Multi-Agent Retrieval-Augmented Generation (RAG) architecture. The system is designed to minimize hallucinations, eliminate outdated responses, and provide grounded, accurate answers without retraining the underlying Large Language Model (LLM).

### 1.2 Scope
The system provides a web-based, text-only customer support chatbot interface in English. It combines a static vector database of pre-indexed FAQs with real-time web crawling of live e-commerce store pages through three coordinating AI agents: a **Manager Agent**, a **Web Agent**, and a **Vector DB Agent**.

### 1.3 Key Technologies
* **Core LLM:** `GPT-5.6 Luna`
* **Embedding Model:** OpenAI `text-embedding-3-small`
* **Vector Database:** Pinecone
* **Web Crawling & Parsing:** `httpx`, `asyncio`, `BeautifulSoup4`
* **Frontend Interface:** Streamlit
* **Language & Environment:** Python 3.13, VS Code
* **Evaluation:** `bert-score` (`bert-base-uncased`) and Human Evaluation

---

## 2. System Overview
Traditional RAG chatbots depend on a single static vector database, which requires frequent re-indexing whenever store policies, prices, or product details change. This system solves that problem through a hierarchical multi-agent setup:
1. A **Manager Agent** receives the customer query from the Streamlit UI and dispatches asynchronous calls to two sub-agents.
2. A **Web Agent** dynamically decides whether to crawl relevant live store URLs using an asynchronous crawler tool or respond directly.
3. A **Vector DB Agent** embeds the query, retrieves the top-$k$ ($k=3$) semantically similar FAQ entries from Pinecone, and produces a grounded answer.
4. The **Manager Agent** merges both intermediate outputs into one concise, accurate final response.

---

## 3. Functional Requirements

### FR-1: User Chat Interface
* The system shall provide a web-based chat interface built with Streamlit where customers can submit text queries.
* The interface shall maintain conversation history using session state and display a loading spinner while agents process a request.

### FR-2: Manager Agent Orchestration
* The Manager Agent (`GPT-5.6 Luna`) shall act as the central entry point for all user queries.
* It shall execute asynchronous (`asyncio`) calls to both the Web Agent and the Vector DB Agent concurrently to minimize latency.
* It shall synthesize both agents' outputs into a single, coherent, customer-ready final response.

### FR-3: Web Agent (Real-Time Retrieval)
* The Web Agent (`GPT-5.6 Luna`) shall operate with system instructions containing an approved list of target store URLs to prevent fabricated links.
* Based on query intent, the agent shall decide whether live web crawling is required.
* When required, it shall invoke an asynchronous `crawl_urls` tool (`httpx` + `asyncio` + `BeautifulSoup4`) to strip HTML boilerplate (`<script>`, `<style>`, `<nav>`) and extract clean text from relevant pages.
* For general greetings or non-retrieval queries, the agent shall reply directly without invoking the crawler.

### FR-4: Vector DB Agent (Semantic Retrieval)
* The Vector DB Agent shall convert incoming queries into numerical vectors using OpenAI's `text-embedding-3-small` model.
* It shall query the Pinecone vector database using cosine similarity to retrieve the top 3 (`top_k = 3`) most relevant FAQ passages.
* It shall pass the user query and retrieved context to `GPT-5.6 Luna` to generate a strictly grounded intermediate response.

### FR-5: Data Preprocessing & Ingestion
* The offline ingestion pipeline shall clean, categorize, and structure e-commerce FAQ records (CSV/JSON via Pandas) before embedding.
* Vector embeddings shall be generated once per record using `text-embedding-3-small` and stored in Pinecone to avoid redundant API calls.

### FR-6: Evaluation & Logging
* The system shall support exporting query-response pairs to JSON (`question`, `actual_answer`, `chatbot_answer`, `category`) for automated BERT semantic similarity scoring and manual human review.

---

## 4. Non-Functional Requirements

### NFR-1: Accuracy & Groundedness
* Responses must be grounded in either Pinecone-retrieved FAQs or live crawled webpage text to minimize hallucinations and outdated information.

### NFR-2: Performance & Latency
* Parallel asynchronous execution of the Web Agent, Vector DB Agent, and multi-URL crawler (`httpx` + `asyncio`) shall reduce overall response waiting time compared to sequential requests.

### NFR-3: Cost Efficiency & Maintainability
* The system shall rely on external knowledge retrieval rather than LLM fine-tuning or retraining, keeping operational and update costs low.
* The modular agent architecture shall allow individual agents, prompts, or models to be updated independently.

### NFR-4: Security
* API keys (e.g., `OPENAI_API_KEY`, Pinecone credentials) shall be loaded securely via environment variables using Python's `os` module and never hardcoded in source files.

### NFR-5: Usability
* The Streamlit frontend shall require no technical setup from end users and present responses in a clear, conversational layout.

---

## 5. System Constraints & Assumptions
* Interactions are limited to text-based queries in English (voice and multilingual support are reserved for future work).
* Live crawling accuracy depends on the availability and HTML structure of the target store's webpages.
* Pre-trained API models are used as-is without custom model training.
