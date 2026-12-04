# RAG, Human-in-the-Loop & Subgraphs with LangGraph

A hands-on Python project demonstrating Retrieval-Augmented Generation (RAG), Human-in-the-Loop (HITL) approval workflows, and modular parent–child subgraphs using LangGraph and Groq.

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-blue" alt="Python">
  <img src="https://img.shields.io/badge/LangGraph-Workflow%20Orchestration-green" alt="LangGraph">
  <img src="https://img.shields.io/badge/LLM-Groq-orange" alt="Groq">
  <img src="https://img.shields.io/badge/Notebooks-Jupyter-orange" alt="Jupyter">
</p>

## Overview

This repository is a practical learning project for building stateful LLM applications with LangGraph. It brings together three important ideas:

- **RAG:** connect an LLM to external information so responses can be grounded in retrieved context.
- **Human-in-the-Loop (HITL):** pause graph execution for a human decision before continuing a sensitive or approval-required action.
- **Subgraphs:** build smaller, reusable graphs and compose them inside a parent graph, with either separate or shared state.

The notebooks and Python examples are intended for learning, experimentation, and understanding how these patterns work.

## What You'll Learn

### 1. Retrieval-Augmented Generation (RAG)

The project includes a RAG notebook (`13_rag.ipynb`) in the repository workspace. Use it to explore the document-retrieval workflow and how retrieved context can be used by an LLM. The exact loaders, embedding model, and vector-store configuration depend on the implementation in that notebook.

### 2. Human-in-the-Loop with LangGraph

`14_hitl.ipynb` demonstrates an approval checkpoint using LangGraph's `interrupt()` and `Command(resume=...)` APIs.

The graph:
1. Receives a user question.
2. Pauses execution and exposes an approval payload.
3. Waits for a human decision.
4. Resumes from the checkpoint.
5. Either returns an approved LLM response or a rejection message.

A checkpointer (`MemorySaver`) and a thread ID are used to preserve the graph state while it is paused.

### 3. Tool-Calling Chatbot with and without HITL

Two standalone Python examples demonstrate the difference between an approval-gated tool and an automatically executed tool:

| File | Purpose |
|---|---|
| `chatbot_with_hitl.py` | Tool-calling chatbot that pauses for human approval before the simulated stock-purchase action |
| `chatbot_without_hitl.py` | Tool-calling chatbot that executes the simulated purchase tool without an approval pause |

Both examples use a Groq chat model, LangGraph's `ToolNode`, conditional tool routing, and in-memory checkpointing. The stock-purchase function is a **simulation**, not a real brokerage integration.

### 4. LangGraph Subgraphs

Two notebooks demonstrate common subgraph composition patterns:

| Notebook | Concept |
|---|---|
| `15_subgraphs.ipynb` | A child graph with its own `SubState`; the parent graph invokes it and maps the child's translated output into parent state |
| `15_subgraph_shared.ipynb` | A child graph built with the same state schema as the parent, demonstrating shared-state subgraph composition |

The examples use an LLM to generate an English answer and a subgraph to translate that answer into Hindi.

## Repository Contents

```text
RAG-HITL-SUBGRAPH/
│
├── 13_rag.ipynb                 # RAG learning notebook (already in the workspace)
├── 14_hitl.ipynb                # Human-in-the-Loop interrupt and resume example
├── 15_subgraphs.ipynb           # Subgraph with separate child state
├── 15_subgraph_shared.ipynb     # Subgraph using shared parent state
├── chatbot_with_hitl.py         # Tool-calling chatbot with human approval
├── chatbot_without_hitl.py     # Tool-calling chatbot without human approval
├── intro-to-ml.pdf              # Supporting learning material (if included)
├── .env.example                 # Environment-variable template (safe placeholders only)
├── .gitignore                   # Files and folders excluded from Git
└── README.md
```

Add other project files to this tree as you upload them. Do not commit `.env`, `.venv/`, notebook checkpoints, or API credentials.

## Tech Stack

| Component | Technology |
|---|---|
| Language | Python |
| LLM provider | Groq |
| Chat model used in examples | `llama-3.3-70b-versatile` |
| Workflow orchestration | LangGraph |
| LLM integration | LangChain |
| Human approval | LangGraph `interrupt()` and `Command` |
| Checkpointing | `MemorySaver` |
| Notebook environment | Jupyter Notebook |

## Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/yashpandey1234/RAG-HITL-SUBGRAPH.git
cd RAG-HITL-SUBGRAPH
```

### 2. Create and activate a virtual environment

**Windows PowerShell**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install the packages used by the Python examples

```bash
python -m pip install --upgrade pip
pip install langgraph langchain-core langchain-groq python-dotenv requests jupyter ipykernel
```

The RAG notebook may require additional packages depending on its loader, embedding, and vector-store implementation. Install any notebook-specific dependencies shown in its import cells.

### 4. Configure environment variables

Create your local `.env` file from the safe template:

**Windows PowerShell**

```powershell
Copy-Item .env.example .env
```

**macOS / Linux**

```bash
cp .env.example .env
```

Add your own API keys to `.env`:

```env
GROQ_API_KEY=your_groq_api_key
ALPHA_VANTAGE_API_KEY=your_alpha_vantage_api_key
```

Only add variables that are required by the notebook or script you are running. Keep `.env` private and never commit it.

> **Security:** The example scripts should read the Alpha Vantage key from an environment variable rather than keeping a key in the source code. Before publishing, replace any hard-coded key in both chatbot scripts with an environment-variable lookup.

### 5. Start Jupyter

```bash
jupyter notebook
```

Open the notebooks in sequence:

1. `13_rag.ipynb`
2. `14_hitl.ipynb`
3. `15_subgraphs.ipynb`
4. `15_subgraph_shared.ipynb`

Run the cells from top to bottom after configuring the required environment variables and notebook-specific dependencies.

## Run the Python Chatbot Examples

### With Human-in-the-Loop approval

```bash
python chatbot_with_hitl.py
```

When the chatbot requests the simulated stock-purchase tool, the graph pauses and displays an approval prompt. Enter `yes` to approve; any other response declines the simulated purchase.

### Without Human-in-the-Loop approval

```bash
python chatbot_without_hitl.py
```

This version runs the simulated purchase tool without pausing for a human decision.

Example prompts:

```text
What is the latest stock price of AAPL?
Buy 2 shares of TSLA.
```

The stock-price tool uses Alpha Vantage. API availability, rate limits, and returned data depend on your Alpha Vantage account and service response. The purchase tool is only a demonstration and does not place a real trade.

## Key LangGraph Concepts

| Concept | Description |
|---|---|
| `StateGraph` | Defines the nodes and transitions of a workflow |
| Nodes | Python functions that read graph state and return updates |
| Edges | Define the execution path between nodes |
| Conditional edges | Route execution based on the current state or tool-call result |
| `ToolNode` | Executes tool calls requested by the LLM |
| `tools_condition` | Routes to the tool node when the assistant requests a tool |
| `interrupt()` | Pauses graph execution and requests external input |
| `Command(resume=...)` | Resumes a paused graph with a human decision or supplied value |
| Checkpointer | Saves graph state so execution can continue after an interrupt |
| Subgraph | A compiled graph used as a node within another graph |

## Important Notes

- `MemorySaver` stores checkpoint data in memory. It is suitable for demonstrations, but it is not durable storage across application restarts.
- Use a distinct `thread_id` for each independent conversation.
- Never expose API keys in notebooks, Python files, screenshots, commits, or public issue reports.
- The stock-purchase example is simulated and must not be treated as a financial or brokerage application.
- This repository is a learning project; review and test code before adapting it for production.

## Learning Resources

- [LangGraph Documentation](https://docs.langchain.com/oss/python/langgraph/overview)
- [LangGraph Interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts)
- [LangGraph Subgraphs](https://docs.langchain.com/oss/python/langgraph/use-subgraphs)
- [Groq Documentation](https://console.groq.com/docs/overview)
- [Jupyter Documentation](https://docs.jupyter.org/)

## Contributing

Suggestions, improvements, and educational examples are welcome. If you find an issue, please open a GitHub issue with the steps to reproduce it. For larger changes, create a feature branch and submit a pull request.

## License

No license has been specified in this repository documentation. Add a `LICENSE` file if you want to grant others explicit permission to use, modify, and distribute this project.

---

If this project helps you understand LangGraph, RAG, HITL, or subgraph design, consider giving the repository a star.
