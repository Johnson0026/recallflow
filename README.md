# RecallFlow — LangGraph Web UI Chat with Long-Term Memory

**Author:** Johnson Pillai (Roll No: 150096724110) · **Course:** B.Tech CSE, ITM Skills University  
**Assignment:** LangGraph Web UI Chat  
**Repository:** https://github.com/Johnson0026/recallflow

RecallFlow is a full-stack conversational AI web app built on **LangGraph**, **LangChain**, and the **Model Context Protocol (MCP)**. Every chat message flows through an explicit `StateGraph` that manages identity checks, episodic logging, multi-store memory retrieval, citation validation, and periodic background consolidation.

---

## Architecture Overview

### 1. Chat Turn Graph (`app/graph.py`)

Each user message invokes `chat_graph.ainvoke(state)`:

```mermaid
flowchart LR
    START([START]) -->|use_memory = false| incognito
    START -->|use_memory = true| identity
    incognito --> END1([END])
    identity -->|speaker mismatch| END2([END])
    identity -->|verified| save_user
    save_user --> recall --> agent --> validate --> save_answer --> maybe_sleep --> END3([END])
```

- **`incognito`**: Replies using only the current browser session history without reading or writing persistent memory.
- **`identity`**: Detects if a message introduces a different user profile and pauses before modifying the active profile's memory.
- **`save_user` / `save_answer`**: Logs raw turns verbatim in SQLite (`app/episodic.py`) with FTS5 full-text search.
- **`recall`**: Queries the MCP memory server (`recall_memory`) across semantic facts (Qdrant), episodic history (SQLite FTS5), and learned skills (MongoDB).
- **`agent`**: Runs a LangChain agent (`ChatGroq`) that can invoke up to 3 additional MCP memory tools during reasoning.
- **`validate`**: Strips any fabricated `[F:..]`, `[E:..]`, or `[P:..]` citation tags that were not actually retrieved.
- **`maybe_sleep`**: Triggers the background consolidation graph every 4 turns.

### 2. Consolidation "Sleep" Graph (`app/consolidation.py`)

```mermaid
flowchart LR
    START([START]) --> load
    load -->|no new episodes| finish
    load -->|new episodes| extract --> integrate_facts --> integrate_skills --> decay --> finish --> END([END])
```

Unconsolidated episodes are distilled into atomic bi-temporal facts (Qdrant), versioned procedural skills (MongoDB), and decayed along an Ebbinghaus forgetting curve so stale low-importance details archive cleanly while critical facts stay pinned.

---

## Project Structure

| Path | Purpose |
|---|---|
| `app/graph.py` | LangGraph chat workflow and MCP-backed LangChain agent |
| `app/consolidation.py` | Background LangGraph sleep/consolidation pipeline |
| `app/mcp_server.py` | MCP server exposing 6 memory tools, 1 resource, and 1 prompt |
| `app/episodic.py` | SQLite + FTS5 episodic turn log |
| `app/semantic.py` | Qdrant vector store with bi-temporal fact tracking & decay |
| `app/procedural.py` | MongoDB procedural skill store with Thompson sampling |
| `app/guard.py` | Prompt Guard 2 + heuristic defense against memory poisoning |
| `app/server.py` | FastAPI backend serving the API and static UI |
| `static/` | Indigo-themed chat UI, memory drawer, and interactive SVG mascot |
| `eval/` | Dataset and ablation benchmark |

---

## Running Locally

```bash
git clone https://github.com/Johnson0026/recallflow.git
cd recallflow
export GROQ_API_KEY="your_groq_api_key"
./run.sh
```

Then open `http://localhost:8000` in your browser.
