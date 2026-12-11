# Hi, I'm Rokia Faysal 

**AI Engineer (LLM applications · RAG)** with a Flutter background — based in Egypt, open to remote roles.

B.Sc. in AI Engineering, Delta University (2026) — Very Good with Honors.
I build LLM features end to end: retrieval, prompts, evaluation, safety checks, and the API and container around them.

---

## Featured projects

### [Mums — Arabic maternal-care AI assistant](https://github.com/Rokiafaysal/mums_chatbot)
Arabic-first RAG assistant over 3,920 maternal and infant care articles, with a **medical safety layer** that blocks unsafe infant recommendations, plus voice input and output.
`FastAPI` · `Docker` · `LlamaIndex` · `Qdrant` · `Cohere Aya` · `Whisper` · `Guardrails`
*Graduation project (team of 3) — my part: scraped and built the 3,920-article Arabic dataset, co-built the full RAG chat pipeline, and owned the FastAPI backend and Docker setup.*

### [Advanced RAG Chatbot — chat with any PDF](https://github.com/Rokiafaysal/advanced-rag-chatbot)
Retrieval with FAISS, reranking with a cross-encoder (bge-reranker), and answers grounded only in the document.
Evaluated with **RAGAS** on 20 questions: faithfulness 1.00 · answer relevancy 0.85 · context precision 1.00.
`Groq (Llama 3.3 70B)` · `Sentence Transformers` · `FAISS` · `bge-reranker` · `RAGAS` · `Gradio`

### [SmartFAQ — semantic FAQ search](https://github.com/Rokiafaysal/SmartFAQ)
Semantic search over 85K+ product Q&A pairs, matching on intent instead of keywords.
`Sentence Transformers` · `FAISS` · `Hugging Face`

### [Resilient LLM Client — production patterns for LLM APIs](https://github.com/Rokiafaysal/resilient-llm-client)
Async client that runs LLM requests concurrently, validates every response with Pydantic, and retries transient failures with exponential backoff and jitter. About 4x faster than sequential on a 20-request batch, with failure scenarios covered by mocked-transport tests.
`asyncio` · `httpx` · `Pydantic` · `pytest` · `Groq (OpenAI-compatible API)`

---

##  Skills

**LLM apps:** RAG · Embeddings · Vector search (FAISS, Qdrant) · Reranking · Prompt engineering · LLM evaluation (RAGAS) · Guardrails
**Models & APIs:** Groq · Cohere · Llama · Hugging Face · LangChain · LlamaIndex
**Backend:** Python · FastAPI · Pydantic · asyncio · pytest · Docker
**Mobile:** Flutter / Dart — building production apps at Nile Soft (incl. an RFID stocktaking app live with a client)

## 🌱 Currently building
Turning my RAG chatbot into a production service: FastAPI + pgvector + function calling + guardrails + a CI-run eval set.

---

📫 [LinkedIn](https://www.linkedin.com/in/rokia-faysal-824674283) · ✉️ Rokiafaysal44@gmail.com
