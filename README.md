# RAG + HITL + Subgraphs with LangGraph

A hands-on LangGraph learning project focused on building Retrieval-Augmented Generation (RAG) workflows and understanding how larger agent workflows can be organized with subgraphs and human-in-the-loop (HITL) patterns.

This repository is intended as a practical, notebook-driven reference. It brings together the concepts and experiments developed while learning LangChain and LangGraph.

---

## ✨ Project Overview

Retrieval-Augmented Generation (RAG) improves an LLM's answers by retrieving relevant information from external documents and providing that information as context.

The RAG notebook included in this project demonstrates the following workflow:

1. Load a PDF document.
2. Split the document into smaller, overlapping text chunks.
3. Generate embeddings using Hugging Face sentence-transformer models.
4. Store and search the embeddings with FAISS.
5. Retrieve the most relevant chunks for a user's question.
6. Expose retrieval as a LangChain tool.
7. Use a LangGraph state graph to decide when the tool should be called and return an answer with an LLM.

The repository is named around RAG, HITL, and subgraphs. Individual notebooks should be used as the source of truth for the exact implementation of each concept; not every concept is necessarily implemented in every notebook.

## 🧠 Concepts Covered

- **Retrieval-Augmented Generation (RAG):** Grounding LLM responses in retrieved document content.
- **Document loading and splitting:** PDF ingestion with `PyPDFLoader` and chunking with `RecursiveCharacterTextSplitter`.
- **Embeddings:** Semantic representation using Hugging Face sentence-transformer models.
- **Vector search:** Similarity retrieval using FAISS.
- **Tool calling:** Connecting retrieval functions to an LLM with `bind_tools`.
- **LangGraph:** Defining state, nodes, edges, and conditional tool execution with `StateGraph`.
- **Subgraphs and HITL:** Learning patterns for composing graph workflows and adding human review/approval steps. Refer to the relevant notebook implementation before assuming a particular workflow is present.

## 🏗️ RAG Workflow

```text
                  PDF Document
                       |
                       v
                 PyPDFLoader
                       |
                       v
          Recursive Text Splitter
              (1000 / 200)
                       |
                       v
             Hugging Face Embeddings
          (all-MiniLM-L6-v2)
                       |
                       v
                 FAISS Index
                       |
                       v
User Question ---> Retriever (top 4)
                       |
                       v
                 RAG Tool
                       |
                       v
                LangGraph Chat
                 (StateGraph)
                       |
             Tool call required?
                  /       \
                Yes        No
                 |          |
                 v          |
              ToolNode      |
                 |          |
                 +----> Chat Node
                            |
                            v
                       Final Answer
```

## 🧰 Technology Stack

| Area | Technology |
|---|---|
| Language | Python |
| Notebook environment | Jupyter Notebook |
| LLM orchestration | LangChain |
| Agent workflow | LangGraph |
| LLM provider | Groq |
| Embeddings | Hugging Face Sentence Transformers |
| Vector store | FAISS |
| PDF ingestion | PyPDF |
| Environment variables | python-dotenv |

## 📁 Repository Contents

The repository is notebook-oriented. The exact files may grow as more lessons and experiments are added.

| File / Folder | Description |
|---|---|
| `13_rag.ipynb` | PDF-based RAG workflow with FAISS retrieval, a retrieval tool, and LangGraph tool calling |
| `15_subgraphs.ipynb` | Notebook for exploring subgraphs in LangGraph |
| `.env.example` | Template showing the environment variables required locally |
| `.gitignore` | Excludes secrets, virtual environments, caches, and generated files |
| `README.md` | Project documentation |

Add or update the table as additional notebooks and modules are included.

## 🚀 Getting Started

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

If PowerShell blocks activation, run this for the current terminal session:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
pip install langchain langchain-openai langchain-community langchain-groq langchain-huggingface langgraph python-dotenv faiss-cpu pypdf sentence-transformers ipykernel
```

### 4. Configure environment variables

Copy the example file and add your own key locally:

**Windows PowerShell**

```powershell
Copy-Item .env.example .env
```

Add your Groq key to `.env`:

```env
GROQ_API_KEY=your_groq_api_key_here
```

Never commit `.env` or paste real API keys into source code or notebooks.

### 5. Add your source PDF

Place the PDF used by the notebook in the expected location. For the current RAG notebook, the loader references:

```text
intro-to-ml.pdf
```

If your PDF has a different name or location, update the `PyPDFLoader(...)` path in the notebook.

### 6. Run the notebooks

Open the project folder in VS Code, select the virtual environment as the Jupyter kernel, and run the notebook cells in order.

## 🔐 Security

- Keep API keys in a local `.env` file.
- `.env` is excluded by `.gitignore`.
- Share only `.env.example`, containing placeholder values.
- If a key is accidentally committed or shared, revoke it and generate a replacement. Removing the file in a later commit does not make a leaked key safe.

## 👤 Author

**Yash Pandey**  
GitHub: [@yashpandey1234](https://github.com/yashpandey1234)

---

⭐ If you find this repository useful, consider giving it a star.
