## Hi, I'm Suleiman

**AI Engineering Student · B.Sc. Computer Science @ University of Duisburg-Essen**
Focus: LLM Engineering · Agentic AI · Retrieval-Augmented Generation · Computer Vision

I build AI systems with **production in mind** — from architecture to deployment.
Currently going deep on **agentic AI with LangGraph** and multi-step reasoning pipelines.

---

## Featured Projects

### [Hybrid AI Orchestrator](https://github.com/SuleimanAlbalkhi/langgraph-ticket-pipeline) — n8n + LangGraph + FastAPI
**Backoffice ticket automation: Low-Code orchestration (n8n) + Pro-Code agentic AI (LangGraph).**
n8n webhook → FastAPI → LangGraph pipeline (classify → extract + grounding → 2-stage risk guard) → risk-based routing.
Same code in two modes: **on-premise** (Ollama `qwen2.5:3b`, data never leaves the host) or **Azure** (`gpt-4.1-mini`, synthetic data only).
`LangGraph` `FastAPI` `Pydantic v2` `Ollama` `Azure OpenAI` `Azure Container Apps` `n8n` `Docker Compose` `GitHub Actions` `Langfuse`
→ Labeled dev + holdout sets, one change per eval run · holdout: risk recall 7/7, 0 invented names, cloud p95 2.9 s at ~$0.0008/ticket
→ Deploy via OIDC + Managed Identity + Key Vault (no stored secrets) · masked Langfuse traces · alert on model failures

### [Research Engine](https://github.com/SuleimanAlbalkhi/research-engine) — LangGraph Agentic Research Agent
Sourced research report with human query approval and scored self-correction.
`LangGraph` `Human-in-the-Loop` `DuckDuckGo / Tavily` `Pydantic v2` `Ollama / OpenAI`
→ Parallel web search · evaluate→retry loop · swappable LLM and search backends


### [On-Premise RAG Chatbot](https://github.com/SuleimanAlbalkhi/rag-chatbot) — Privacy-First
Local LLM chatbot for SMEs — no API keys, no cloud, no data leaves the machine.
`LangChain` `Ollama (Llama 3.2:3b)` `ChromaDB` `nomic-embed-text` `Streamlit`

### [explainable-pistol-detection](https://github.com/SuleimanAlbalkhi/explainable-pistol-detection) - Bachelor's Thesis: Explainable Computer Vision
Comparison & validation of YOLOv12-nano vs. U-Net for weapon detection & segmentation.
`PyTorch` `YOLOv12` `U-Net` `Grad-CAM++` `Explainable AI`
→ Metrics: mAP · IoU · Precision · Recall | Focus: XAI in safety-critical systems

---

## 🛠 Tech Stack

**AI & ML**
`LangChain` · `LangGraph` · `RAG` · `Agentic AI` · `Ollama` · `ChromaDB` · `pgvector` · `PyTorch`
`YOLOv8–v12` · `U-Net` · `Grad-CAM` · `Hugging Face` · `Prompt Engineering` · `CNN`

**Backend & Infrastructure**
`Python` · `FastAPI` · `PostgreSQL` · `Docker` · `Docker Compose` · `REST APIs` · `JWT` · `n8n`
`Azure (Container Apps · OpenAI · Key Vault)` · `GitHub Actions CI/CD` · `Langfuse`

**Frontend & Tools**
`Next.js 15` · `TypeScript` · `Streamlit` · `Git`

**Other languages:** Java · C# · SQL

---

## 📫 Get in touch

Open to **full-time roles** in AI Engineering or LLM Development — Germany, NRW region.

[LinkedIn](https://linkedin.com/in/...) · [Email](mailto:suleimanalbalkhi@gmail.com)
