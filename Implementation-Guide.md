# AI-Powered User Story Generator → ADO PO Tool

A complete, beginner-friendly build guide with architecture diagrams, step-by-step VS Code walkthroughs, Git & GitHub versioning, and multiple deployment options.

## Overview

The AI‑assisted user story management tool converts raw input into INVEST‑quality stories, integrates directly with Azure DevOps for push/update, and provides real‑time AI chat to refine titles, descriptions, acceptance criteria, and test data—all within UI‑enforceable actions. 

The system must maintain version history with diff views, support multiple input modes (free text, file uploads, templates), and honor a static project context (persisted project settings, domain notes, user personas, style/tone, and integration keys) that is automatically injected into prompts. 

It also needs GitHub integration to scan the connected repo for developer notes—surfacing relevant code snippets, API schemas, and file links—and to reference branches/PRs when helpful. 

The app should be scalable to support 500 concurrent users, provide sub‑second field updates, log AI interactions for audit, and run securely across major browsers.

-----

### Pre-Requisites Before Continuing Development

Before you proceed with building new features or integrating the backend, complete these preparatory steps:

1.  **Preserve the Lovable UI**

      * Keep your existing Vite/React Lovable-generated frontend intact. This will remain the primary UI scaffold.

2.  **Archive Old Docs and README**

      * Move all current `/docs` contents and the auto-generated `README.md` to a dated archive:
          * `/docs/_archive_2025-08/`
          * `/docs/_archive_2025-08/README_legacy.md`
      * This preserves history while removing outdated/conflicting info from the active workspace.

3.  **Create a New /docs Structure**

    ```
    /docs
     /diagrams             # Exported architecture and flow diagrams (PNG/PDF)
     Implementation_Guide.md     # This updated guide
     API_Endpoints.md          # Backend endpoint specs
     Deployment_Instructions.md  # UI + backend deployment details
     /ADRs                 # Architecture Decision Records
    ```

4.  **Write a New Root README**

    `** (root)`

    ````
    # LoveStory Builder (AI-Powered User Story Generator → ADO)

    A Vite/React/TypeScript frontend (Lovable scaffold) that integrates with an AI backend to:
    - Generate user stories from structured inputs
    - Optionally retrieve project context via RAG
    - Refine stories with a chat loop
    - Push finalized work items to Azure DevOps (ADO)

    ## Quick Start (UI)
    ```bash
    npm install
    npm run dev
    ````

    **Backend (planned)**

    The Python FastAPI backend will provide `/generate` and `/push-to-ado` endpoints. See `docs/Implementation_Guide.md` for details.

    **Repo Layout**

    ```
    / src/      # React UI
    / backend/    # Python backend (planned)
    / docs/     # Documentation
    ```

5.  **Add `docs/README.md`**

    ```markdown
    # Documentation (v2)

    This folder is the single source of truth for the project.
    - `Implementation_Guide.md` — main build guide
    - `diagrams/` — exported diagrams
    - `ADRs/` — Architecture Decision Records

    Legacy content lives in `docs/_archive_2025-08/`.
    ```

6.  **Add `docs/ADRs/ADR-0001-docs-reset.md`**

    ```
    # ADR-0001: Reset Documentation Set (2025-08-12)

    ## Context
    Existing docs were outdated and conflicted with current direction.

    ## Decision
    Archive all prior docs into `docs/_archive_2025-08/` and create a clean, canonical set.

    ## Consequences
    - Clear onboarding
    - Legacy info preserved for reference
    ```

7.  **Add a stub `docs/Implementation_Guide.md`**

    ```
    # Implementation Guide (Stub)

    This guide will detail:
    - Environment setup (UI + backend)
    - Backend endpoints and workflow
    - Deployment instructions

    Refer to `docs/API_Endpoints.md` and `docs/Deployment_Instructions.md` for supplemental information.
    ```

8.  **Add the Python Backend**

      * Create `/backend` with:
          * `llm_client.py`
          * `prompts.py`
          * `rag_pipeline.py`
          * `ado_integration.py`
          * `api.py` (FastAPI entry point)
      * Backend should expose endpoints for story generation, refinement, and ADO push.

9.  **Connect UI to Backend**

      * Update API calls in your React UI to hit backend endpoints for story workflows.

10. **Version Control Strategy**

      * Create a branch: `chore/docs-backend-overhaul`
      * Commit changes with clear messages (e.g., `docs: reset docs, add backend`)
      * Merge into `main` after review

11. **Plan Deployment**

      * Decide whether to deploy UI + backend together (Docker/monorepo) or separately (Vercel for UI, Render/Azure for backend).

Once these pre-requisites are complete, continue with backend integration, RAG enhancements, ADO API wiring, and deployment steps as described in the full implementation guide.

-----

### 0\) Who This Is For

  * You have very basic familiarity with Python and GitHub (almost beginner).
  * You’re using the VS Code desktop app on Windows (Mac/Linux notes included where useful).
  * You need a guide that is explicit and runnable, with too much detail rather than too little.

**What you’ll build:**

  * A modular **AI-powered User Story Generator** that can:
    1.  Generate a story from structured inputs
    2.  Optionally retrieve context with **RAG** (style guides, prior stories)
    3.  Allow refinement through a chat-style loop
    4.  Push to Azure DevOps (ADO) as a work item

-----

### 1\) Architecture At A Glance

#### 1.1 Component Diagram (Mermaid)

```mermaid
flowchart LR
  subgraph UI[User Interface]
    F1[Raw Input Form]
    F2[Refinement Chat]
    F3[Push to ADO]
  end

  subgraph App[Application Backend]
    P[Prompt Templates]
    RAG[Retriever (FAISS/Chroma + HF Embeddings)]
    LLM[LLM Client (OpenAI via LangChain)]
    RF[Refinement Logic]
    ADO[ADO Client]
  end

  subgraph KB[Knowledge Sources]
    KB1[Style Guides / Personas]
    KB2[Past User Stories]
  end

  F1 -->|role, goal, benefit| P
  P --> LLM
  F2 --> RF --> LLM
  KB1 --> RAG
  KB2 --> RAG
  RAG --> P
  LLM -->|story & suggestions| UI
  F3 --> ADO -->|REST API| Azure[(Azure DevOps)]
```

#### 1.2 End-to-End Flow (Mermaid)

```mermaid
sequenceDiagram
  participant U as User
  participant UI as UI (Gradio/React)
  participant B as Backend
  participant R as Retriever (Vector DB)
  participant M as LLM
  participant D as Azure DevOps

  U->>UI: Enter role, goal, benefit
  UI->>B: Submit structured input
  B->>R: (Optional) Retrieve relevant context
  R-->>B: Context chunks
  B->>M: Prompt (input + context)
  M-->>B: Generated user story
  B-->>UI: Show story + chat panel
  U->>UI: Ask for refinements
  UI->>B: Refinement request
  B->>M: Refine with current story + request
  M-->>B: Refined content/suggestion
  B-->>UI: Apply/Undo suggestion
  U->>UI: Push to ADO
  UI->>B: Final story fields
  B->>D: Create work item via REST API
  D-->>B: Work item URI/ID
  B-->>UI: Success status
```

-----

### 2\) Project Structure & Files

Create this structure so code is discoverable, testable, and deployment-friendly.

```
ai_story_builder/
│
├─ main.py            # Entry point (CLI or quick run)
├─ llm_client.py          # LLM factory + helpers
├─ prompts.py           # All prompt templates
├─ rag_pipeline.py          # Retrieval setup (FAISS/Chroma + embeddings)
├─ refinement.py          # Chat/refinement orchestration
├─ ado_integration.py       # Push stories to ADO (REST)
├─ ui_gradio.py         # Optional: local web UI
│
├─ requirements.txt       # Dependencies
├─ .env.example         # Example secrets template (copy to .env)
├─ .gitignore         # Ensures secrets and venv are never committed
│
├─ data/
│  ├─ knowledge_base.txt   # Example doc for RAG (replace with your files)
│  └─ sample_story_input.json
│
└─ docs/
   ├─ diagrams/          # PNG/PDF exports of diagrams (for InfoSec)
   └─ README.md          # High-level project overview
```

-----

### 3\) Prerequisites

#### 3.1 Install Software

  * **Python 3.10+** – https://www.python.org/downloads/
  * **Git** – https://git-scm.com/downloads
  * **VS Code (Desktop)** – https://code.visualstudio.com/

#### 3.2 VS Code Extensions (install these)

  * Python (Microsoft)
  * Pylance (Microsoft)
  * GitHub Pull Requests and Issues (GitHub)
  * Git Graph (mhutchie) – optional but helpful
  * .env (dotenv) support – optional

#### 3.3 GitHub Account

  * Make sure you can sign in at https://github.com and create repositories.

-----

### 4\) Setup in VS Code (Step-by-Step)

This section is intentionally verbose. Follow it exactly if you’re new to VS Code.

#### 4.1 Create/Clone the Project

1.  Open VS Code Desktop.

2.  Clone (if you already have a GitHub repo):

      * Press `Ctrl+Shift+P` → type `Git: Clone` → paste your repo URL → choose a local folder.
      * When prompted, **Open** the cloned folder.

    OR

    Create New Folder & Initialize Git:

      * `File` → `Open Folder…` → select/create `ai_story_builder`.
      * Open the Terminal: `Terminal` → `New Terminal`.
      * Initialize Git: `git init`

#### 4.2 Create a Virtual Environment

In the VS Code Terminal (bottom panel):
`python -m venv .venv`

Activate it:

  * **Windows:** `.venv\Scripts\activate`
  * **Mac/Linux:** `source .venv/bin/activate`

The terminal prompt should now start with `(.venv)`.

#### 4.3 Select the Python Interpreter in VS Code

1.  Press `Ctrl+Shift+P` → `Python: Select Interpreter`.
2.  Choose the interpreter inside your project’s `.venv`.

#### 4.4 Add Project Files

Create the folders/files from Section 2. In VS Code Explorer (left), right-click the folder → `New File` or `New Folder`.

Add this `.gitignore` at project root:

```
# Python
__pycache__/
*.pyc

# Environments
.venv/
.env

# VS Code
.vscode/

# OS
.DS_Store
Thumbs.db
```

Add `requirements.txt`:

```
openai
langchain
langchain-openai
langchain-community
langgraph
huggingface_hub
sentence-transformers
faiss-cpu
chromadb
tiktoken
pypdf
pypdf2
python-dotenv
gradio
requests
```

(Optional packages like `bitsandbytes`, `crewai`, `serper` can be added later.)

Install dependencies:
`pip install -r requirements.txt`

#### 4.5 Configure Secrets

Create `.env.example` (committable template) and `.env` (your real secrets; never commit):

`.env.example`

```
OPENAI_API_KEY=replace_me
ADO_ORG_URL=[https://dev.azure.com/YourOrg](https://dev.azure.com/YourOrg)
ADO_PROJECT=YourProject
ADO_PAT=replace_me
```

`.env` (copy from example and fill in real values)

```
OPENAI_API_KEY=sk-...
ADO_ORG_URL=[https://dev.azure.com/YourOrg](https://dev.azure.com/YourOrg)
ADO_PROJECT=YourProject
ADO_PAT=<your_personal_access_token>
```

**Security:** Never commit `.env`. The `.gitignore` above protects you.

#### 4.6 Run Code in VS Code

Two ways:

  * **Integrated Terminal:** `python main.py`
  * **Run and Debug (F5):** create a debug config.

Create `.vscode/launch.json`:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Python: main.py",
      "type": "python",
      "request": "launch",
      "program": "${workspaceFolder}/main.py",
      "console": "integratedTerminal",
      "envFile": "${workspaceFolder}/.env"
    }
  ]
}
```

Now press `F5` to run with breakpoints and environment variables.

#### 4.7 Set Breakpoints & Debug

  * Open `main.py` → click in the gutter left of a line number to set a red dot (breakpoint).
  * Press `F5` (Run and Debug).
  * Use the Debug toolbar (Continue, Step Over, Step Into) to inspect variables.
  * Watch variables in the Run and Debug sidebar.

-----

### 5\) Git & GitHub: Daily Workflow (Public Repo)

#### 5.1 One-Time: Create Remote on GitHub

1.  Go to https://github.com → `New repository`.
2.  Name: `ai_story_builder` → Visibility: `Public` → `Create`.
3.  Copy the remote URL.
    In VS Code terminal, connect local repo to remote:
    `git remote add origin <your-remote-url>`

#### 5.2 Branching Model (Simple)

  * `main` – stable
  * `feature branches`: `feature/rag`, `feature/ado-push`, etc.
    Create and switch to a feature branch:
    `git checkout -b feature/rag`

#### 5.3 Daily Loop

```bash
git status               # see changes
git add .                  # stage all (or add specific files)
git commit -m "feat: add RAG pipeline skeleton"
git push -u origin feature/rag
```

Open a Pull Request on GitHub → Review → Merge to main.
**Tip:** Never commit `.env` or `.venv`. Your `.gitignore` prevents it.

#### 5.4 Tagging Releases (Optional)

```bash
git tag -a v0.1.0 -m "first working end-to-end"
git push origin v0.1.0
```

-----

### 6\) Core Concepts (Explained Simply)

#### 6.1 Prompt Templates (What & Why)

  * A **prompt template** is a reusable text pattern with variables.
  * You fill it with values (project name, role, goal), and send the final prompt to the LLM.
  * Keep templates in `prompts.py` so they’re consistent across features (generate, refine, dev notes).

#### 6.2 RAG: Retrieval-Augmented Generation

  * LLMs are generalists; **RAG** injects specific knowledge (your style guide, personas, prior stories).
  * **Steps:**
    1.  Load documents → 2) Split into chunks → 3) Create embeddings → 4) Store in a vector DB → 5) Retrieve relevant chunks by similarity at runtime → 6) Include those chunks in the prompt.

#### 6.3 Azure DevOps Integration

  * We create a work item (e.g., Product Backlog Item or User Story) via the **ADO REST API**.
  * You authenticate using a **Personal Access Token (PAT)**.
  * We send a JSON Patch document with fields like `System.Title`, `System.Description`, `System.Tags`, etc.

-----

### 7\) Implementation (Code You Can Run)

#### 7.1 `llm_client.py`

```python
import os
from dotenv import load_dotenv
from langchain_openai import ChatOpenAI

load_dotenv()

# Central factory so you can later swap models/providers in one place

def make_llm(temperature: float = 0.2) -> ChatOpenAI:
    api_key = os.getenv("OPENAI_API_KEY")
    if not api_key:
        raise RuntimeError("OPENAI_API_KEY not set. Did you populate .env?")
    return ChatOpenAI(temperature=temperature)
```

#### 7.2 `prompts.py`

```python
from langchain.prompts import PromptTemplate

# Initial story sentence template
_generate_user_story_template = """
You are helping write a user story for the project "{{project_name}}".

Project Description:
{{project_description}}

User Persona:
{{relevant_persona}}

AI Preferences:
- Tone: {{tone}}
- Format: {{format}}

Now generate a user story using this exact format:
"As a {{role}}, I want to {{goal}} so that {{benefit}}."

Only return the formatted user story sentence.
"""

prompt_template_user_story = PromptTemplate.from_template(_generate_user_story_template)

# Refinement prompt (improves current story)
_refine_template = """
You will refine the existing user story according to the user's request.

Current Story:
{{current_story}}

Request:
{{request}}

Return only the updated story or the specific field(s) requested. Be concise.
"""

prompt_template_refine = PromptTemplate.from_template(_refine_template)
```

#### 7.3 `rag_pipeline.py`

```python
from typing import Optional
from langchain_community.document_loaders import TextLoader, PyPDFLoader
from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain_community.embeddings import HuggingFaceEmbeddings
from langchain_community.vectorstores import FAISS

# Build a FAISS vector store from a text or PDF file

def build_vectorstore(doc_path: str, chunk_size: int = 800, chunk_overlap: int = 120) -> FAISS:
    loader = PyPDFLoader(doc_path) if doc_path.lower().endswith(".pdf") else TextLoader(doc_path)
    docs = loader.load()

    splitter = RecursiveCharacterTextSplitter(chunk_size=chunk_size, chunk_overlap=chunk_overlap)
    chunks = splitter.split_documents(docs)

    embeddings = HuggingFaceEmbeddings(model_name="sentence-transformers/all-mpnet-base-v2")
    return FAISS.from_documents(chunks, embeddings)

# Helper to get a retriever with k results

def make_retriever(vectorstore: FAISS, k: int = 5):
    return vectorstore.as_retriever(k=k)

# Format retrieved docs for prompt injection

def format_docs(docs) -> str:
    return "\n\n".join(doc.page_content for doc in docs)
```

#### 7.4 `refinement.py`

```python
from langchain_core.runnables import RunnablePassthrough
from langchain.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser

# Simple RAG QA chain (for demonstrations and KB questions)

def make_rag_chain(retriever, llm):
    template = """
    You are an assistant for question-answering tasks.
    Use the following pieces of retrieved context to answer the question.
    If you don't know, say you don't know. Keep answers concise.

    Question: {question}
    Context: {context}
    Answer:
    """
    prompt = ChatPromptTemplate.from_template(template)

    def _format_context(docs):
        return "\n\n".join(doc.page_content for doc in docs)

    chain = ({
        "context": retriever | _format_context,
        "question": RunnablePassthrough()
    } | prompt | llm | StrOutputParser())

    return chain
```

#### 7.5 `ado_integration.py`

```python
import os
import base64
import requests
from dotenv import load_dotenv

load_dotenv()

# Create an ADO work item (e.g., Product Backlog Item)
# work_item_type examples: "Product Backlog Item", "User Story", "Task"

def create_work_item(
    title: str,
    description_html: str,
    tags: str = "",
    story_points: float | None = None,
    work_item_type: str = "Product Backlog Item"
) -> dict:
    org_url = os.getenv("ADO_ORG_URL")
    project = os.getenv("ADO_PROJECT")
    pat = os.getenv("ADO_PAT")
    if not (org_url and project and pat):
        raise RuntimeError("ADO_ORG_URL, ADO_PROJECT, or ADO_PAT missing in .env")

    url = f"{org_url}/{project}/_apis/wit/workitems/${work_item_type}?api-version=7.0"

    # Azure DevOps uses Basic auth with PAT; username can be blank
    token = base64.b64encode(f":{pat}".encode("utf-8")).decode("utf-8")
    headers = {
        "Content-Type": "application/json-patch+json",
        "Accept": "application/json",
        "Authorization": f"Basic {token}"
    }

    body = [
        {"op": "add", "path": "/fields/System.Title", "value": title},
        {"op": "add", "path": "/fields/System.Description", "value": description_html}
    ]

    if tags:
        body.append({"op": "add", "path": "/fields/System.Tags", "value": tags})

    if story_points is not None:
        body.append({"op": "add", "path": "/fields/Microsoft.VSTS.Scheduling.StoryPoints", "value": story_points})

    resp = requests.post(url, json=body, headers=headers, timeout=30)
    resp.raise_for_status()
    return resp.json()
```

#### 7.6 `ui_gradio.py` (Optional Local Web UI)

```python
import gradio as gr
from llm_client import make_llm
from prompts import prompt_template_user_story

# Minimal demo UI: generate the initial sentence from raw inputs

def _generate(project_name, project_description, persona, tone, fmt, role, goal, benefit):
    llm = make_llm(temperature=0.3)
    prompt = prompt_template_user_story.format(
        project_name=project_name,
        project_description=project_description,
        relevant_persona=persona,
        tone=tone,
        format=fmt,
        role=role,
        goal=goal,
        benefit=benefit,
    )
    return llm.invoke(prompt).content

with gr.Blocks(title="AI Story Builder") as demo:
    gr.Markdown("# AI-Powered User Story Generator")

    with gr.Row():
        project_name = gr.Textbox(label="Project Name")
        persona = gr.Textbox(label="User Persona")
    project_description = gr.Textbox(label="Project Description", lines=3)

    with gr.Row():
        tone = gr.Textbox(value="Professional and concise", label="Tone")
        fmt = gr.Textbox(value='Must follow: "As a [user], I want [goal] so that [benefit]".', label="Format Guidance")

    with gr.Row():
        role = gr.Textbox(label="Role")
        goal = gr.Textbox(label="Goal")
        benefit = gr.Textbox(label="Benefit")

    btn = gr.Button("Generate User Story")
    out = gr.Textbox(label="Generated Story")

    btn.click(_generate, inputs=[project_name, project_description, persona, tone, fmt, role, goal, benefit], outputs=out)

if __name__ == "__main__":
    demo.launch(server_name="0.0.0.0", server_port=7860)
```

#### 7.7 `main.py` (Hello-World + CLI Quick Test)

```python
from llm_client import make_llm
from prompts import prompt_template_user_story

# Minimal test to ensure your API key & environment work

def hello_world():
    llm = make_llm(temperature=0.0)
    prompt = prompt_template_user_story.format(
        project_name="Tox Studies Dashboard",
        project_description="A visualization tool for study directors.",
        relevant_persona="Study Director",
        tone="Professional and concise",
        format='Must follow: "As a [user], I want [goal] so that [benefit]".',
        role="Admin",
        goal="reset a password",
        benefit="users don’t contact support",
    )
    story = llm.invoke(prompt).content
    print("Generated Story:\n", story)

if __name__ == "__main__":
    hello_world()
```

Run: `python main.py` or press `F5` in VS Code (after setting up `launch.json`).

-----

### 8\) Testing, Logging & Debugging

#### 8.1 Smoke Test

  * Verify `.venv` is active → `python --version` prints a version.
  * `python main.py` prints a story that starts with “As a …”.

#### 8.2 Common Issues

  * `Module not found` → Did you run `pip install -r requirements.txt` inside the activated venv?
  * `API key error` → Is `.env` present? Does `OPENAI_API_KEY` start with `sk-`?
  * `Unauthorized to ADO` → Check PAT scopes (Work Items: Read & Write).

#### 8.3 Add Basic Logging (Optional)

  * Insert `print()` statements near prompt creation and before ADO POSTs.
  * Or configure Python’s `logging` module:
    ```python
    import logging
    logging.basicConfig(level=logging.INFO)
    ```

#### 8.4 Inspect Retrieval Results (When you add RAG)

  * After you build the vector store, run a quick query and print top docs’ snippets before sending to the LLM.

-----

### 9\) Deployments (Pick One Now, Add Others Later)

You asked for both pushing code to GitHub and deploying the tool somewhere. Below are options from simplest to more enterprise-ready.

#### 9.1 Local App (Easiest)

  * Run `python ui_gradio.py` locally.
  * Access at `http://localhost:7860`.

#### 9.2 Hugging Face Spaces (Simple Hosted UI)

**Why:** Free tier, easy Gradio hosting, good for demos.

1.  Push code to GitHub (public repo).
2.  Create a HF Space → `Gradio` template.
3.  Connect your GitHub repo or upload files.
4.  In Space Secrets, add `OPENAI_API_KEY`.
5.  Set App File to `ui_gradio.py`.
6.  Click `Deploy`; open the Space URL.

#### 9.3 Render (Python Web Service)

**Why:** Straightforward, deploys a web service from your repo.

1.  Push code to GitHub.
2.  Create new Web Service on Render; connect repo.
3.  Build Command: `pip install -r requirements.txt`
4.  Start Command: `python ui_gradio.py`
5.  Add env vars: `OPENAI_API_KEY`.

#### 9.4 Azure App Service (Closer to Enterprise)

**Why:** Azure-native; common in corporate environments.

1.  Package as a simple Flask app or keep Gradio.
2.  In Azure Portal → `App Service` → `Create` (Python runtime).
3.  Use Deployment Center to connect GitHub repo.
4.  Configure Application Settings (env vars: `OPENAI_API_KEY`, ADO keys if server-side push is needed).
5.  Deploy; test the public URL.

#### 9.5 Docker (Portable)

Add `Dockerfile`:

```docker
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 7860
ENV PYTHONUNBUFFERED=1
CMD ["python", "ui_gradio.py"]
```

Build & run locally:

```bash
docker build -t story-builder:latest .
docker run -p 7860:7860 --env-file .env story-builder:latest
```

For cloud (Azure Container Apps/AKS), push to a registry (GHCR/ACR) and deploy.

-----

### 10\) Security & InfoSec Checklist

  * Secrets in `.env` only; never commit.
  * Use least-privilege PAT in ADO (only Work Items write permission).
  * Log minimal data; avoid logging raw secrets or full prompts that include customer data.
  * Provide diagram exports (PNG/PDF) under `docs/diagrams/` for review.
  * Document external calls: OpenAI API (outbound), ADO REST (outbound), optional HF Spaces/Render if used.

-----

### 11\) VS Code Quick Reference (Cheat Sheet)

  * Terminal: `Ctrl+` → new terminal
  * Run file: Right-click file → `Run Python File in Terminal`
  * Select Interpreter: `Ctrl+Shift+P` → `Python: Select Interpreter`
  * Set Breakpoint: Click gutter next to a line number
  * Start Debug: `F5`
  * Git Panel: Left sidebar Source Control icon → stage/commit/push

-----

### 12\) Git & GitHub Quick Reference

  * Init repo: `git init`
  * Check status: `git status`
  * Stage changes: `git add .`
  * Commit: `git commit -m "message"`
  * Set remote: `git remote add origin <url>`
  * Push: `git push -u origin main`
  * New branch: `git checkout -b feature/name`
  * Merge via PR: Open GitHub → `Pull Requests` → `New` → `Merge`

**Mermaid (simple Git flow):**

```mermaid
flowchart LR
  A[main] --> B[feature/rag]
  B --> C[PR]
  C --> D[merge]
  D --> A
```

-----

### 13\) Appendix

#### 13.1 Glossary (Plain-English)

  * **LLM:** Large Language Model; the AI that generates text.
  * **Prompt Template:** A pattern with variables you fill to guide the LLM.
  * **RAG:** Retrieval-Augmented Generation; injecting retrieved documents into prompts.
  * **Embedding:** Numeric vector representing text meaning; used for similarity search.
  * **Vector Store:** Database for embeddings (FAISS/Chroma).
  * **ADO:** Azure DevOps; platform for work tracking and source control.
  * **PAT:** Personal Access Token; secret used to authenticate to ADO.
  * **Gradio:** Python library for quick web UIs.

#### 13.2 Exporting Diagrams for InfoSec

  * Open this guide → copy Mermaid code blocks → use a Mermaid live editor to export PNG/PDF.
  * Save under `docs/diagrams/`.

-----

### 14\) Your Next Steps

1.  Create the folders/files as shown.
2.  Populate `.env` from `.env.example`.
3.  Install requirements; run `python main.py` (or `F5`) → confirm Hello-World story.
4.  Optional: run `python ui_gradio.py` → test at `http://localhost:7860`.
5.  Commit, push to GitHub, and pick a deployment path (HF Spaces is quickest).

Done\! You now have a complete, extensible foundation for an AI-powered User Story Generator with ADO integration.