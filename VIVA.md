# RecallFlow — Viva Reference

**Author:** Johnson Pillai (Roll No: 150096724110)

## Quick Summary
RecallFlow is a LangGraph-orchestrated conversational agent with three persistent memory stores: episodic logs (SQLite + FTS5), bi-temporal semantic facts (Qdrant), and versioned procedural skills (MongoDB). Every 4 turns, a background consolidation graph extracts facts, resolves contradictions, and applies an Ebbinghaus forgetting curve.

## Key Design Decisions
- **Why LangGraph?** Each turn follows an explicit `StateGraph` (`app/graph.py`) with conditional routing (`incognito` vs `identity` -> `save_user` -> `recall` -> `agent` -> `validate` -> `save_answer` -> `maybe_sleep`) and list reducers (`steps`, `tool_calls`) for full observability.
- **Why three databases?**
  - **SQLite + FTS5 (`app/episodic.py`)**: Exact verbatim log of every turn for provenance and keyword recall.
  - **Qdrant (`app/semantic.py`)**: Semantic vector search over atomic facts with payload filtering for active vs. superseded vs. quarantined status.
  - **MongoDB (`app/procedural.py`)**: Nested skill documents with version arrays and Thompson-sampling success counters.
- **How are contradictions handled?** Candidate facts matching `(subject, predicate)` or cosine > 0.6 are evaluated by an LLM judge to reinforce duplicates, supersede outdated facts (`valid_to`), or quarantine untrusted injections.
- **How does MCP fit in?** The LangChain agent acts as an MCP client (`langchain-mcp-adapters`) calling `app/mcp_server.py` over streamable HTTP with profile isolation enforced via the `X-Mnemos-Profile` header.
