# 🤖 LLM-Basics: Complete Hands-On Guide to LLMs, RAG, Agents & MCP

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Google%20Gemini-google--genai-4285F4?style=for-the-badge&logo=google&logoColor=white" alt="Gemini" />
  <img src="https://img.shields.io/badge/LangChain-Agents%20%26%20RAG-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain" />
  <img src="https://img.shields.io/badge/LangGraph-Multi--Agent-FF6B6B?style=for-the-badge" alt="LangGraph" />
  <img src="https://img.shields.io/badge/ChromaDB-Vector%20Store-FF9F1C?style=for-the-badge" alt="ChromaDB" />
  <img src="https://img.shields.io/badge/Streamlit-Interactive%20UI-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit" />
  <img src="https://img.shields.io/badge/MCP-FastMCP%20Server-6C63FF?style=for-the-badge" alt="MCP" />
</p>

> **A structured, 36-day hands-on engineering curriculum taking you from your very first LLM API call to production RAG pipelines, Multimodal AI, LangGraph multi-agent orchestration, persistent memory systems, and Model Context Protocol (MCP) servers.** 🚀

---

## 📑 Table of Contents

- [🌟 Repository Overview](#-repository-overview)
- [🗺️ Learning Roadmap (Big Picture)](#-learning-roadmap-big-picture)
- [📚 Detailed Curriculum Breakdown](#-detailed-curriculum-breakdown)
  - [🧱 Phase 1: Foundations, Prompts, Tokens & Context (Days 01–07)](#-phase-1-llm-foundations-tokens--context-days-0107)
  - [🔍 Phase 2: Embeddings, Vector Search & Production RAG (Days 08–15)](#-phase-2-embeddings-vector-search--production-rag-days-0815)
  - [🛠️ Phase 3: Tool Calling, Agent Loops & Finance Agent (Days 16–19)](#-phase-3-tool-calling-agent-loops--real-apps-days-1619)
  - [🖼️ Phase 4: Multimodal AI & Model Comparison (Days 20–24)](#-phase-4-multimodal-ai--model-comparison-days-2024)
  - [🕸️ Phase 5: LangChain, LangGraph & Multi-Agent Systems (Days 26–34)](#-phase-5-langchain-langgraph--multi-agent-systems-days-2634)
  - [🔌 Phase 6: Model Context Protocol — MCP (Days 35–36)](#-phase-6-model-context-protocol--mcp-days-3536)
- [🧠 Deep-Dive Submodules Included](#-deep-dive-submodules-included)
- [🚀 Standalone Apps & Utility Files](#-standalone-apps--utility-files)
- [📁 Complete Project Structure](#-complete-project-structure)
- [⚙️ Quick Start & Setup](#-quick-start--setup)
- [💡 Core Concepts Cheat Sheet](#-core-concepts-cheat-sheet)

---

## 🌟 Repository Overview

This repository is a practical, **code-first learning path** designed so you don't just use AI wrappers — you understand **how everything works underneath**:

1. **Raw SDK First:** Start directly with `google-genai` to understand tokens, costs, stateless chat loops, embeddings, cosine similarity, chunking, vector databases, and manual tool-calling loops.
2. **Real UI Projects:** Build interactive **Streamlit** apps like an **FAQ PDF Bot** (RAG) and a **Personal Finance Agent** (Function Calling).
3. **Orchestration Frameworks:** Graduate to **LangChain** and **LangGraph** for explicit state graphs, Human-in-the-Loop approvals, Multi-Agent Supervisors, and Agent Handoffs.
4. **Standardized Tooling (MCP):** Decouple agent tools into a standalone **FastMCP** server.
5. **Deep Dives:** Master **Short-Term & Long-Term Memory** (with PostgreSQL) and **GPT Architecture From Scratch** (PyTorch).

---

## 🗺️ Learning Roadmap (Big Picture)

```mermaid
flowchart LR
    P1["🧱 Phase 1: Days 01-07<br/>API, Prompts, Tokens & Memory"] --> P2["🔍 Phase 2: Days 08-15<br/>Embeddings, Vector DB & RAG"]
    P2 --> P3["🛠️ Phase 3: Days 16-19<br/>Tool Calling & Agent Loops"]
    P3 --> P4["🖼️ Phase 4: Days 20-24<br/>Multimodal & Model Comparison"]
    P4 --> P5["🕸️ Phase 5: Days 26-34<br/>LangChain, LangGraph & Multi-Agent"]
    P5 --> P6["🔌 Phase 6: Days 35-36<br/>MCP Servers & Protocol Agents"]

    D1["🧠 memory-in-llms-main<br/>STM & LTM with Postgres"] -.-> P5
    D2["🏗️ LLMs-from-scratch-main<br/>Transformer & GPT Internals"] -.-> P1
```

---

## 📚 Detailed Curriculum Breakdown

### 🧱 Phase 1: LLM Foundations, Tokens & Context (Days 01–07)

Understand how Large Language Models actually receive input, measure cost, and create the illusion of memory across stateless HTTP/API requests.

| Day | File | Emoji & Topic | Detailed Explanation |
| :--- | :--- | :--- | :--- |
| **01** | [`01_chat_api.ipynb`](./01_chat_api.ipynb) | 💬 **First Chat API** | Installs `google-genai` and `python-dotenv`, loads `GEMINI_API_KEY` from `.env`, initializes `genai.Client`, and sends your first prompt to Gemini. |
| **02** | [`02_prompts_gemini.ipynb`](./02_prompts_gemini.ipynb) | 🎯 **System vs User Prompts** | Compares responses with and without system instructions — showing how a **System Prompt** controls role, tone, and rules while the **User Prompt** carries the task. |
| **03** | [`03_tokens.ipynb`](./03_tokens.ipynb) | 🧩 **Tokenization** | Explains how text is split into subword **tokens** (using OpenAI's tokenizer concepts & code) before an LLM ever sees your sentence. |
| **04** | [`04_tokens_to_cost.ipynb`](./04_tokens_to_cost.ipynb) | 💸 **Token Economics & Prompt Efficiency** | Demonstrates why tokens are the currency of AI (input + output billing), comparing vague prompts vs. constrained prompts for cost and quality. |
| **05** | [`05_chat_memory.ipynb`](./05_chat_memory.ipynb) | 🧠 **The Illusion of Memory** | Proves that LLMs are **stateless** — models don't remember your name unless the application resends conversation history on every turn. |
| **06** | [`06_context_window.ipynb`](./06_context_window.ipynb) | 📏 **Context Window Limits** | Explains model token ceilings (e.g., Gemini 2.5 Flash ~1M, GPT-4 ~128K, Claude 4 ~200K) and why chatbots forget once conversation history overflows. |
| **07** | [`07_chat_bot.ipynb`](./07_chat_bot.ipynb) | 🤖 **Budget-Aware Chatbot** | Builds a multi-turn Gemini chatbot that stores structured conversation history and tracks real token usage against a budget. |

---

### 🔍 Phase 2: Embeddings, Vector Search & Production RAG (Days 08–15)

LLMs only know their training data — they don't know **your private PDFs or notes**. **Retrieval-Augmented Generation (RAG)** bridges that gap by converting documents into vectors, retrieving the most relevant chunks, and passing them as grounded context.

```mermaid
flowchart LR
    subgraph Indexing["📥 Offline Indexing Pipeline"]
        PDF["📄 Raw PDF / Docs"] --> Chunk["✂️ Chunking<br/>(Size + Overlap)"]
        Chunk --> Embed1["🔢 Embedding Model<br/>(gemini-embedding-001)"]
        Embed1 --> VDB[("🗄️ Vector Database<br/>(ChromaDB)")]
    end

    subgraph Query["🔎 Online Retrieval & Generation"]
        UserQ["❓ User Question"] --> Embed2["🔢 Query Embedding"]
        Embed2 --> Sim["📐 Cosine Similarity<br/>Top-K Search"]
        VDB --> Sim
        Sim --> Context["📋 Relevant Chunks"]
        Context --> Prompt["📝 Augmented Prompt"]
        UserQ --> Prompt
        Prompt --> LLM["🤖 Gemini LLM"]
        LLM --> Answer["✅ Grounded Answer"]
    end
```

| Day | File | Emoji & Topic | Detailed Explanation |
| :--- | :--- | :--- | :--- |
| **08** | [`08_embeddings.ipynb`](./08_embeddings.ipynb) | 🔢 **Understanding Embeddings** | Converts text into high-dimensional numerical vectors so computers can compare meaning mathematically. |
| **09** | [`09_cosine_similarity.ipynb`](./09_cosine_similarity.ipynb) | 📐 **Cosine Similarity** | Computes angle-based similarity between embedding vectors from scratch to measure semantic closeness. |
| **10** | [`10_semantic_search.ipynb`](./10_semantic_search.ipynb) | 🔎 **Semantic Search** | Moves beyond keyword matching — searches documents by conceptual meaning even when exact words differ. |
| **11** | [`11_rag_basics.ipynb`](./11_rag_basics.ipynb) | 📚 **RAG Basics** | Implements the full **Retrieve → Augment → Generate** workflow from scratch without heavy abstractions. |
| **12** | [`12_chunking.ipynb`](./12_chunking.ipynb) | ✂️ **Chunking Strategies** | Splits large multi-page documents into manageable, overlapping chunks so key facts aren't cut in half. |
| **13** | [`13_vector_database.ipynb`](./13_vector_database.ipynb) | 🗄️ **Vector Databases (ChromaDB)** | Replaces volatile in-memory arrays with **ChromaDB** so embeddings persist cleanly across restarts. |
| **14** | [`14_production_rag.ipynb`](./14_production_rag.ipynb) | 🏭 **Production RAG Pipeline** | Combines `PDF Extraction → Chunking → Embedding → ChromaDB → Retrieval → Gemini Answer` into a unified pipeline. |
| **15** | [`Faq Bot/app.py`](./Faq%20Bot/app.py) & [`app.py`](./app.py) | 💬 **FAQ Bot (Streamlit UI)** | Interactive PDF Q&A web app featuring PDF upload, ChromaDB indexing, chat answers, and live sidebar token counters. |
| **Bonus** | [`RAG_with_ColPali.ipynb`](./RAG_with_ColPali.ipynb) | 👁️ **Visual RAG with ColPali** | Multimodal document RAG that embeds PDF pages visually as images, capturing charts/tables without brittle OCR. |

---

### 🛠️ Phase 3: Tool Calling, Agent Loops & Real Apps (Days 16–19)

A standard LLM only predicts text. **Tool Calling (Function Calling)** lets the model emit structured requests to run Python functions, inspect real results, and iterate inside an **Agent Loop** until the user's task is complete.

```mermaid
flowchart TD
    Start(["👤 User Request"]) --> LLM["🧠 LLM Decides Next Action"]
    LLM --> Check{"🔧 Tool Call<br/>Requested?"}
    Check -- "Yes (e.g., add_expense)" --> Exec["⚙️ Execute Python Tool"]
    Exec --> Obs["📥 Append Tool Output<br/>to Conversation State"]
    Obs --> LLM
    Check -- "No (Final Answer Ready)" --> Final(["✅ Return Response to User"])
```

| Day | File | Emoji & Topic | Detailed Explanation |
| :--- | :--- | :--- | :--- |
| **16** | [`16_tool_calling.ipynb`](./16_tool_calling.ipynb) | 🔧 **Single Tool Calling** | Exposes a single Python function to Gemini so the model can invoke it with typed arguments when needed. |
| **17** | [`17_multiple_tools.ipynb`](./17_multiple_tools.ipynb) | 🧰 **Multiple Tools** | Registers multiple tools with `FunctionDeclaration` schemas and lets the model pick the right tool dynamically. |
| **18** | [`18_agent_loop.ipynb`](./18_agent_loop.ipynb) | 🔄 **The Agent Loop** | Builds a multi-step `Think → Call Tool → Feed Result → Repeat` loop so an agent can chain multiple tool calls in sequence. |
| **19** | [`Finance Agent/app.py`](./Finance%20Agent/app.py) | 💰 **Personal Finance Agent** | Complete Streamlit app that tracks expenses in natural language using 5 tools: `add_expense`, `get_all_expenses`, `get_expenses_by_category`, `get_spending_summary`, and `delete_expense`. |

---

### 🖼️ Phase 4: Multimodal AI & Model Comparison (Days 20–24)

Goes beyond text-only AI into **vision**, **multimodal embeddings**, and evaluating **speed vs. reasoning trade-offs** across Gemini models.

| Day | File | Emoji & Topic | Detailed Explanation |
| :--- | :--- | :--- | :--- |
| **20** | [`20_image_input.ipynb`](./20_image_input.ipynb) | 🖼️ **Image Input Basics** | Sends images directly to Gemini so the model can see, analyze, and describe visual content. |
| **21** | [`21_image_text_prompting.ipynb`](./21_image_text_prompting.ipynb) | 🎨 **Image + Text Prompting** | Demonstrates how changing the text prompt dramatically transforms the visual analysis output on the same image. |
| **22** | [`22_multimodal_embeddings.ipynb`](./22_multimodal_embeddings.ipynb) | 🌐 **Multimodal Embeddings** | Embeds text, images, and audio into a single unified vector space using `gemini-embedding-2-preview`. |
| **24** | [`24_model_comparison.ipynb`](./24_model_comparison.ipynb) | ⚡ **Model Comparison & Reasoning** | Compares `Gemini 2.5 Flash-Lite` (ultra-fast, lightweight) against `Gemini 2.5 Flash` (multimodal, 1M context) on reasoning puzzles. |

---

### 🕸️ Phase 5: LangChain, LangGraph & Multi-Agent Systems (Days 26–34)

Transitions from manual boilerplate to industry-standard orchestration with **LangChain** and **LangGraph** — enabling stateful graphs, human approvals, and collaborating teams of specialist agents.

```mermaid
flowchart TD
    User(["👤 User Task"]) --> Sup["🧭 Supervisor / Router Agent"]
    Sup -->|"Research Task"| A1["🔍 Specialist Agent A"]
    Sup -->|"Analysis / Action"| A2["🛠️ Specialist Agent B"]
    A1 <-->|"Direct Handoff (Day 34)"| A2
    A2 --> HITL{"✋ Human-in-the-Loop<br/>Approve Action? (Day 32)"}
    HITL -- "Approved" --> Exec["✅ Execute & Update Graph State"]
    HITL -- "Rejected / Edited" --> Sup
    Exec --> Out(["📤 Final Output"])
```

| Day | File | Emoji & Topic | Detailed Explanation |
| :--- | :--- | :--- | :--- |
| **26** | [`26_langchain_intro.ipynb`](./26_langchain_intro.ipynb) | 🦜 **LangChain Agents** | Replaces manual Day-18 agent loops with LangChain's high-level agent creation in just a few lines of code. |
| **27** | [`27_agent_memory.ipynb`](./27_agent_memory.ipynb) | 💾 **Agent Memory** | Equips LangChain agents with conversational memory so follow-up queries work seamlessly. |
| **28** | [`28_multiple_tools.ipynb`](./28_multiple_tools.ipynb) | 🧰 **LangChain Multi-Tool Agents** | Uses `@tool` decorators to bind multiple tools cleanly without verbose manual schema declarations. |
| **29** | [`29_langchain_rag.ipynb`](./29_langchain_rag.ipynb) | 🔗 **LangChain RAG** | Connects vector retrieval directly into a LangChain agent workflow. |
| **30** | [`30_langgraph_intro.ipynb`](./30_langgraph_intro.ipynb) | 🕸️ **LangGraph Basics** | Opens the agent "black box" by building explicit **State**, **Nodes**, and **Edges** with `StateGraph`. |
| **31** | [`31_langgraph_tool_agent.ipynb`](./31_langgraph_tool_agent.ipynb) | 🤖 **LangGraph Tool Agent** | Implements a transparent, debuggable tool-calling agent loop as a LangGraph state machine. |
| **32** | [`32_human_in_the_loop.ipynb`](./32_human_in_the_loop.ipynb) | ✋ **Human-in-the-Loop (HITL)** | Pauses graph execution before sensitive tool calls so a human reviewer can approve, edit, or reject actions. |
| **33** | [`33_multi_agent_supervisor.ipynb`](./33_multi_agent_supervisor.ipynb) | 👔 **Multi-Agent Supervisor** | Builds a supervisor node that delegates specialized subtasks to dedicated worker agents. |
| **34** | [`34_agent_handoffs.ipynb`](./34_agent_handoffs.ipynb) | 🤝 **Agent Handoffs** | Enables peer-to-peer handoffs where agents transfer control directly to another specialist without a central bottleneck. |

---

### 🔌 Phase 6: Model Context Protocol — MCP (Days 35–36)

Instead of rewriting tool integrations for every agent framework, **MCP** provides a universal protocol — **"USB-C for AI"** — so any agent can dynamically discover and execute tools hosted on an external MCP server.

```mermaid
flowchart LR
    Agent["🕸️ LangGraph Agent<br/>(36_mcp_agent.ipynb)"] <-->|"MCP Protocol (stdio)"| Server["🔌 FastMCP Server<br/>(notes_server.py)"]
    Server --> T1["📝 add_note"]
    Server --> T2["🔍 search_notes"]
    Server --> T3["📋 list_notes"]
    T1 <--> Store[("📄 notes_data.json")]
    T2 <--> Store
    T3 <--> Store
```

| Day | File | Emoji & Topic | Detailed Explanation |
| :--- | :--- | :--- | :--- |
| **35** | [`35_mcp_server.ipynb`](./35_mcp_server.ipynb) & [`notes_server.py`](./notes_server.py) | 🔌 **Build an MCP Server** | Creates a `FastMCP` server (`stdio` transport) exposing `add_note`, `search_notes`, and `list_notes` backed by [`notes_data.json`](./notes_data.json). |
| **36** | [`36_mcp_agent.ipynb`](./36_mcp_agent.ipynb) | 🤖 **LangGraph + MCP Agent** | Connects a LangGraph agent to `notes_server.py` so it discovers and calls external tools dynamically at runtime without importing them. |

---

## 🧠 Deep-Dive Submodules Included

### 1️⃣ [`memory-in-llms-main/`](./memory-in-llms-main/) — Short-Term & Long-Term Memory Architecture

A complete 8-notebook deep dive into production agent memory with LangGraph, `ChatOpenAI`, and PostgreSQL.

```mermaid
flowchart TB
    subgraph STM["⚡ Short-Term Memory (Within a Thread)"]
        S1["1_stm.ipynb: Basic Thread State"]
        S2["2_stm_persistence.ipynb: Postgres Checkpointer"]
        S3["3_stm_trimming.ipynb: Token/Message Trimming"]
        S4["4_stm_deletion.ipynb: Delete Old Messages"]
        S5["5_stm_summarization.ipynb: Rolling Conversation Summary"]
    end

    subgraph LTM["🏛️ Long-Term Memory (Across Sessions)"]
        L1["6_ltm_basics.ipynb: InMemoryStore"]
        L2["7_ltm_implementation.ipynb: Read & Write User Memories"]
        L3["8_ltm_postgres.ipynb: Persistent Postgres Store"]
    end

    Docker[("🐳 docker-compose.yml<br/>PostgreSQL 16 (Port 5442)")] --> S2
    Docker --> L3
```

| File | Topic | Description |
| :--- | :--- | :--- |
| [`1_stm.ipynb`](./memory-in-llms-main/1_stm.ipynb) | ⚡ **STM Basics** | Using `StateGraph` and `MessagesState` for single-thread conversation memory. |
| [`2_stm_persistence.ipynb`](./memory-in-llms-main/2_stm_persistence.ipynb) | 🐘 **STM Persistence** | Saving thread checkpoints in PostgreSQL via `langgraph-checkpoint-postgres`. |
| [`3_stm_trimming.ipynb`](./memory-in-llms-main/3_stm_trimming.ipynb) | ✂️ **STM Trimming** | Keeping message history within token budgets using `InMemorySaver` and trimming. |
| [`4_stm_deletion.ipynb`](./memory-in-llms-main/4_stm_deletion.ipynb) | 🗑️ **STM Deletion** | Explicitly removing older or irrelevant messages from graph state. |
| [`5_stm_summarization.ipynb`](./memory-in-llms-main/5_stm_summarization.ipynb) | 📝 **STM Summarization** | Compressing long conversations into rolling summaries to save tokens while retaining key context. |
| [`6_ltm_basics.ipynb`](./memory-in-llms-main/6_ltm_basics.ipynb) | 🏛️ **LTM Basics** | Introducing `InMemoryStore` for cross-thread user profiles and facts. |
| [`7_ltm_implementation.ipynb`](./memory-in-llms-main/7_ltm_implementation.ipynb) | 🔄 **LTM Implementation** | Building a chatbot that reads existing user memories and writes new ones dynamically. |
| [`8_ltm_postgres.ipynb`](./memory-in-llms-main/8_ltm_postgres.ipynb) | 🗄️ **LTM with PostgreSQL** | Persisting long-term user memories in PostgreSQL for production workloads. |
| [`docker-compose.yml`](./memory-in-llms-main/docker-compose.yml) | 🐳 **Postgres 16 Container** | Spins up a ready-to-use PostgreSQL 16 instance mapped to port `5442`. |

---

### 2️⃣ [`LLMs-from-scratch-main/`](./LLMs-from-scratch-main/) — Transformer & GPT Internals

Includes the official codebase for Sebastian Raschka's book ***Build a Large Language Model (From Scratch)*** — see its [README.md](./LLMs-from-scratch-main/README.md) for the full chapter guide:

- `ch01` – `ch07`: Understanding LLMs, Working with Text Data, Coding Attention Mechanisms, Implementing a GPT Model from Scratch, Pretraining on Unlabeled Data, Finetuning for Classification, and Finetuning to Follow Instructions.
- `appendix-A` – `appendix-E`, `pkg/`, `reasoning-from-scratch/`, and `setup/`: PyTorch fundamentals, KV caching, reasoning models, and environment setup.

---

## 🚀 Standalone Apps & Utility Files

| File / Folder | Emoji & Role | Detailed Description |
| :--- | :--- | :--- |
| [`Faq Bot/app.py`](./Faq%20Bot/app.py) & [`app.py`](./app.py) | 💬 **FAQ Bot (Streamlit)** | Upload any PDF → extracts text with `PyPDF2` → chunks with overlap → embeds via `gemini-embedding-001` → stores in `ChromaDB` → answers questions with live token tracking. |
| [`Faq Bot/requirements.txt`](./Faq%20Bot/requirements.txt) & [`requirements.txt`](./requirements.txt) | 📦 **Core Dependencies** | Lists `streamlit`, `google-genai`, `chromadb`, `PyPDF2`, and `python-dotenv`. |
| [`Finance Agent/app.py`](./Finance%20Agent/app.py) | 💰 **Finance Agent (Streamlit)** | Natural-language personal expense tracker powered by Gemini function calling with live tool-call inspection. |
| [`Finance Agent/requirements.txt`](./Finance%20Agent/requirements.txt) | 📦 **Finance App Deps** | Lists `streamlit`, `google-genai`, and `python-dotenv`. |
| [`notes_server.py`](./notes_server.py) | 🔌 **MCP Notes Server** | Standalone `FastMCP` server (`stdio`) providing `add_note`, `search_notes`, and `list_notes` tools. |
| [`notes_data.json`](./notes_data.json) | 📄 **Notes Storage** | JSON persistence file storing sample notes for the MCP server (`Python tip`, `Meeting note`, `MCP`, `LangGraph`). |
| [`list_models.py`](./list_models.py) | 📋 **Gemini Model Inspector** | CLI script that lists available Gemini models or tests common model names (`gemini-2.0-flash`, `gemini-1.5-flash`, `gemini-1.5-pro`, etc.). |
| [`.env.example`](./.env.example) | 🔐 **Env Template** | Template showing where to place your API key before running notebooks or apps. |

---

## 📁 Complete Project Structure

```text
LLM-basics/
├── 📓 01_chat_api.ipynb ... 07_chat_bot.ipynb          # 🧱 Phase 1: Gemini API, Prompts, Tokens & Memory
├── 📓 08_embeddings.ipynb ... 14_production_rag.ipynb    # 🔍 Phase 2: Embeddings, Similarity, Vector DB & RAG
├── 📓 16_tool_calling.ipynb ... 18_agent_loop.ipynb    # 🛠️ Phase 3: Tool Calling & Agent Loop
├── 📓 20_image_input.ipynb ... 24_model_comparison.ipynb # 🖼️ Phase 4: Vision, Multimodal & Model Benchmarks
├── 📓 26_langchain_intro.ipynb ... 34_agent_handoffs.ipynb # 🕸️ Phase 5: LangChain, LangGraph & Multi-Agent
├── 📓 35_mcp_server.ipynb & 36_mcp_agent.ipynb         # 🔌 Phase 6: Model Context Protocol (MCP)
├── 📓 RAG_with_ColPali.ipynb                           # 👁️ Visual Document RAG with ColPali
├── 📁 Faq Bot/
│   ├── app.py                                          # 💬 Streamlit PDF FAQ Bot
│   └── requirements.txt
├── 📁 Finance Agent/
│   ├── app.py                                          # 💰 Streamlit Personal Finance Agent
│   └── requirements.txt
├── 📁 memory-in-llms-main/
│   ├── 1_stm.ipynb ... 5_stm_summarization.ipynb       # ⚡ Short-Term Memory
│   ├── 6_ltm_basics.ipynb ... 8_ltm_postgres.ipynb     # 🏛️ Long-Term Memory
│   └── docker-compose.yml                              # 🐳 Postgres 16 (port 5442)
├── 📁 LLMs-from-scratch-main/                          # 🏗️ GPT-from-Scratch Book Codebase
├── 🐍 app.py                                           # 💬 Root copy of FAQ Bot UI
├── 🐍 list_models.py                                   # 📋 Gemini Model Lister Utility
├── 🐍 notes_server.py                                  # 🔌 FastMCP Notes Server
├── 📄 notes_data.json                                  # 🗃️ JSON Database for MCP Notes
├── 📄 requirements.txt                                 # 📦 Core Python Dependencies
├── 🔐 .env.example                                     # 🔑 API Key Template
└── 📘 README.md                                        # 📖 You are here!
```

---

## ⚙️ Quick Start & Setup

### 1️⃣ Clone the Repository & Create a Virtual Environment

```bash
git clone <your-github-repo-url>
cd LLM-basics

python -m venv .venv
# Windows (PowerShell)
.venv\Scripts\Activate.ps1
# macOS / Linux
source .venv/bin/activate
```

### 2️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

> [!TIP]
> Notebooks in Phases 4–6 install extra ecosystem packages directly in their setup cells (such as `tiktoken`, `langchain`, `langgraph`, `fastmcp`, and `langchain-mcp-adapters`).

### 3️⃣ Configure Environment Variables 🔐

Create a `.env` file in the root directory (based on [`.env.example`](./.env.example)):

```env
GEMINI_API_KEY=your_google_gemini_api_key
# Optional aliases used by a few specific notebooks/apps:
GEMINI_API_KEY2=your_google_gemini_api_key
GOOGLE_API_KEY=your_google_gemini_api_key
# Required only if running memory-in-llms-main notebooks (uses ChatOpenAI):
OPENAI_API_KEY=your_openai_api_key
```

> [!CAUTION]
> **Before pushing to GitHub:** Never commit your `.env` file or real API keys! Add `.env` and `.venv/` to a `.gitignore` file before running `git push`.

### 4️⃣ Run Apps, Scripts & Databases ▶️

- **Verify available Gemini models:**
  ```bash
  python list_models.py
  ```
- **Launch the FAQ Bot (PDF RAG):**
  ```bash
  streamlit run "Faq Bot/app.py"
  ```
- **Launch the Personal Finance Agent:**
  ```bash
  streamlit run "Finance Agent/app.py"
  ```
- **Start the MCP Notes Server (Days 35–36):**
  ```bash
  python notes_server.py
  ```
- **Start PostgreSQL for Memory Notebooks (`memory-in-llms-main`):**
  ```bash
  cd memory-in-llms-main
  docker compose up -d
  ```

---

## 💡 Core Concepts Cheat Sheet

- **🧩 Token ≠ Word:** Models read subword tokens; both prompt **and** completion tokens count toward billing and context limits.
- **🧠 Stateless APIs:** LLMs have zero built-in memory — chat apps resend, trim, or summarize history on every turn.
- **🔍 RAG Over Fine-Tuning for Knowledge:** Chunk documents, store embeddings in `ChromaDB`, and inject top-k matches at query time.
- **🤖 Agents = LLM + Tools + Loop:** An agent inspects tool outputs in a loop until it has everything needed for a final answer.
- **🕸️ LangGraph = Inspectable Control Flow:** Model complex agent logic as explicit graphs with **Human-in-the-Loop** interrupts and **Multi-Agent** collaboration.
- **🔌 MCP = Universal Tool Protocol:** Write a tool server once (`FastMCP`) and connect any compatible agent without rewriting integrations.

---

<p align="center">
  ⭐ <b>If you find this learning repository helpful, give it a star on GitHub!</b> ⭐
</p>
