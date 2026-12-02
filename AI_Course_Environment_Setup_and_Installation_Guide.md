# AI Course – Environment Setup and Installation Guide

This guide collects the common Windows/PowerShell setup commands and the Python packages used across our practical modules: Python environment setup, Ollama, Streamlit, LangChain, RAG, LangGraph/agent workflows, FastAPI, and MCP.

> **For students:** Run the commands in the VS Code terminal using **PowerShell** unless your instructor says otherwise. Create one virtual environment per project so package versions do not conflict between projects.

---

## 1. Create a project folder

Open PowerShell and move to the location where you want to keep your project. Example:

```powershell
cd C:\AI
mkdir Module6_MCP_Project
cd Module6_MCP_Project
```

You can choose any folder name. If the folder already exists, do not run `mkdir` again; just use `cd` to enter it.

## 2. Create a Python virtual environment

```powershell
python -m venv venv
```

This command creates a folder named `venv` inside the current project. It contains an isolated Python environment for that project. Creating the environment does **not** activate it.

## 3. Activate the environment in PowerShell

```powershell
.\venv\Scripts\Activate.ps1
```

After successful activation, the terminal prompt normally displays `(venv)` at the beginning.

### If PowerShell shows an execution-policy / script-running error

Run this command in the same PowerShell terminal:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

If PowerShell asks for confirmation, type `Y` and press Enter. Then activate the environment again:

```powershell
.\venv\Scripts\Activate.ps1
```

This changes the execution policy for the current Windows user, not the whole computer. If your college/company device is managed and the command is blocked by policy, contact the administrator or use Command Prompt activation below.


After successful activation, it displays `(venv)` before the folder structure you are running.

## 4. Upgrade pip

Activate the environment first, then run:

```powershell
python -m pip install --upgrade pip
```

## 5. Install and start Ollama

Ollama is a separate application/runtime; it is **not** installed using `pip` and does not need to be installed inside the Python virtual environment.

### Step 1: Install Ollama

Download and install Ollama for Windows from the official website:

https://ollama.com/download

After installation, Ollama normally runs in the background on Windows.

### Step 2: Download the chat model

Open PowerShell and run:

```powershell
ollama pull llama3.2:3b
```

### Step 3: Download the embedding model for RAG

```powershell
ollama pull nomic-embed-text
```

### Step 4: Check downloaded models

```powershell
ollama list
```

### Step 5: Start and test the chat model

```powershell
ollama run llama3.2:3b
```

Type a test question to confirm that the model responds. 

If Ollama is installed but its service is not running, start it in a separate terminal:

```powershell
ollama serve
```

Keep that terminal open while using Ollama. If Ollama is already running in the background, you do not need to run `ollama serve` again.

The chat model and embedding model serve different purposes: the chat model generates responses, while the embedding model converts text into vectors for retrieval.

**Important:** Ollama is required for the RAG and Ollama-backed Agentic AI practicals. Students using those projects should install Ollama and download the required models before running the Python application.

## 6. Package installation commands by module

Install only the packages required by the project you are running. You do not need to install every package below for every module. Run these commands after activating the project's virtual environment.

### A. Streamlit applications and basic UI

```powershell
python -m pip install streamlit
```

### B. LangChain fundamentals and document loading

```powershell
python -m pip install langchain langchain-community langchain-core
python -m pip install pypdf
```

These packages were used for LangChain workflows and PDF loading/extraction. `pypdf` is the PDF parsing dependency used with the PDF loader.

### C. RAG practical – PDF, chunking, embeddings, ChromaDB, and Ollama

```powershell
python -m pip install streamlit langchain langchain-community langchain-core
python -m pip install langchain-ollama langchain-chroma chromadb pypdf
```

The practical flow was: load a PDF, split it into chunks, create embeddings, store/search vectors in ChromaDB, retrieve relevant chunks, and ask the local Ollama model to generate an answer.

### D. LangGraph and agent workflow practicals (Module 5)

```powershell
python -m pip install langgraph langchain langchain-core langchain-community
python -m pip install langchain-ollama
```

These packages support graph-based agent workflows, nodes and edges, conditional routing, tool integration, and Ollama-backed chat models.

### E. FastAPI backend (Module 6)

```powershell
python -m pip install fastapi uvicorn
```

Run a FastAPI development server with:

```powershell
uvicorn project_backend:app --reload
```

Replace `project_backend` with the Python filename (without `.py`) if your backend file has a different name. Keep `:app` if the FastAPI instance inside that file is named `app`.

### F. MCP server/client practicals

```powershell
python -m pip install mcp
```

The MCP practical used the Python MCP SDK, including client sessions, standard-I/O server connections, and MCP server tools. The exact import paths can differ between MCP SDK versions, so use the version and imports specified in the project code shared in class.

### G. HTTP requests and environment-variable support (if used by your project)

```powershell
python -m pip install requests python-dotenv
```

Install these only if your project imports them.


## 8. Verify installations

With the project's virtual environment activated, run:

```powershell
python --version
python -m pip --version
python -m pip list
```
```
To check that Ollama is available and responding, run:

```
ollama list
```

## 9. Typical project folder structure

```text
Module_Project/
│
├── venv/                  # Local virtual environment (do not upload to GitHub)
├── main.py                # Application entry point (example)
├── requirements.txt       # Python dependencies for this project
└── README.md              # Project instructions (optional)
```

For the MCP/FastAPI/Streamlit practical, the project may contain additional files such as `project_backend.py`, `weather.py`, `ui_calls.py`, and other modules used by that project.

## 10. Important GitHub notes

- **Do not upload the `venv` folder**. It is large and specific to your computer.
- Upload your Python source files and the project's `requirements.txt`.
- Do not upload API keys, passwords, access tokens, or private `.env` files.
- Students should create their own `venv`, activate it, and install dependencies when a project requirements file is provided.
- Ollama models are downloaded separately on each computer; they are not included in the GitHub repository.

Note: If any packages are missing, please install the required packages.