# Spoiler-Safe Reading Companion (Multi-Agent System)

## Project Overview
The **Spoiler-Safe Reading Companion** is a multi-agent AI assistant designed for readers and book club members. Readers can ask for character recaps, plot summaries, or remaining reading time estimates while specifying their current chapter. The system enforces strict chapter boundaries so upcoming plot twists are never spoiled.

- **Target Users:** Avid readers, book club participants, and students studying literature.
- **Why AI Agents?** Single-prompt LLMs frequently leak major plot twists when discussing well-known books. Separating retrieval/drafting from an independent **Spoiler-Guard Reviewer** inside a reflection loop ensures factual accuracy and strict spoiler prevention.

## Project Structure
```text
spoiler-safe-reader/
├── Spoiler_Safe_Reader.ipynb   # Main Google Colab notebook (agents, guardrails, tests)
├── books_database.json         # Local chapter-indexed book catalog
├── workflow_diagram.png        # Auto-generated LangGraph state diagram
├── reading_companion.log       # Execution, tool-call, and latency logs
├── requirements.txt            # Python dependencies
└── README.md                   # Project documentation
