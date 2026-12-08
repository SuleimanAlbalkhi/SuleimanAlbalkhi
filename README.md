## Hi, I'm Suleiman

**AI Engineering & Process Automation** · LLM applications and agentic workflows, measured on held-out data  
B.Sc. Applied Computer Science, University of Duisburg-Essen (2026) · AI Software Development (part-time), SCALA stage systems

Focus: LLM Engineering · Agentic AI · Retrieval-Augmented Generation · Computer Vision

I build AI systems with **production in mind** — from architecture to deployment.
Currently going deep on **agentic AI with LangGraph** and multi-step reasoning pipelines.

---

## Featured Projects

### [Hybrid AI Orchestrator](https://github.com/SuleimanAlbalkhi/langgraph-ticket-pipeline) — n8n + LangGraph + FastAPI
**Backoffice ticket automation combining Low-Code orchestration with Pro-Code agentic AI.**
Demo flow: n8n webhook → FastAPI → LangGraph pipeline (classify → extract → risk-evaluate) → n8n routing (escalation / normal).
`LangGraph` `FastAPI` `Ollama` `n8n` `Docker Compose` `Pydantic` `Azure`
→ Linear 3-node graph with deterministic grounding · 2-stage risk guard · measured on a held-out set
→ Two modes: **local** (no data leaves the host) · **Azure demo** (Container Apps, Managed Identity, deploy via GitHub Actions + OIDC)

### [On-Premise RAG Chatbot](https://github.com/SuleimanAlbalkhi/rag-chatbot) — Privacy-First
Local LLM chatbot for SMEs — no API keys, no cloud, no data leaves the machine.
`LangChain` `Ollama (qwen2.5:3b)` `ChromaDB` `nomic-embed-text` `Streamlit` `Docker` `Langfuse`
→ Evaluated on a held-out set: 6 / 7 unanswerable questions refused instead of answered with an invented fact · opt-in tracing with masked content

### [Research Engine](https://github.com/SuleimanAlbalkhi/research-engine) — LangGraph Agentic Research Agent
Sourced research report with human query approval and scored self-correction.
`LangGraph` `Human-in-the-Loop` `DuckDuckGo / Tavily` `Pydantic v2` `Ollama / OpenAI`
→ Parallel web search · evaluator names knowledge gaps, a replanner turns them into new queries, duplicate sources are dropped · swappable LLM and search backends

### [Explainable Computer Vision for Pistol Detection: YOLO vs. U-Net](https://github.com/SuleimanAlbalkhi/explainable-pistol-detection) — Bachelor's Thesis
Comparison & validation of YOLOv12-nano vs. U-Net for weapon detection & segmentation.
`PyTorch` `YOLOv12` `U-Net` `Grad-CAM++` `Explainable AI`
→ mAP@50 0.85 (YOLOv12-Nano) vs. 0.41 (U-Net) · Grad-CAM++ analysis

---

## 🛠 Tech Stack

**AI & ML**
`LangChain` · `LangGraph` · `RAG` · `Agentic AI` · `Ollama` · `ChromaDB` · `PyTorch`
`YOLOv12` · `U-Net` · `Grad-CAM++` · `Prompt Engineering` · `CNN`

**Backend & Infrastructure**
`Python` · `FastAPI` · `PostgreSQL` · `Docker` · `Docker Compose` · `REST APIs` · `n8n` · `pytest`

**Cloud & Ops**
`Azure Container Apps` · `Azure OpenAI` · `Managed Identity` · `GitHub Actions` · `Langfuse` · `LangSmith`

**Frontend & Tools**
`Streamlit` · `Git` · `Claude Code`

**Other languages:** Java · SQL<br>
**Languages:** German (C2) · English (B2) · Arabic (native)

---

## 📫 Get in touch

Open to **full-time roles** in AI Engineering or LLM Development — Germany, NRW region.

[LinkedIn](https://www.linkedin.com/in/suleiman-albalkhi-268b1a271) · [Email](mailto:suleimanalbalkhi@gmail.com)
