# Spoiler-Safe Reading Companion (Multi-Agent AI System)

## Project Overview
The **Spoiler-Safe Reading Companion** is a multi-agent AI assistant built for readers and book club members. Users can ask for character recaps, plot summaries, or remaining reading time estimates while specifying their current chapter. The system enforces strict chapter boundaries so upcoming plot twists and endings are never spoiled.

- **Problem Definition:** Readers searching online for character reminders or plot recaps while partway through a book frequently encounter major plot spoilers.
- **Target Users:** Avid readers, book club participants, and literature students.
- **Why Multi-Agent AI?** Single-prompt LLMs frequently leak well-known plot twists when discussing popular books. Separating retrieval and drafting from an independent **Spoiler-Guard Reviewer** inside a reflection loop guarantees chapter-accurate responses and strict spoiler prevention.

## Project Structure
```text
spoiler-safe-reader/
├── Spoiler_Safe_Reader.ipynb   # Main Google Colab notebook (agents, guardrails, tests)
├── books_database.json         # Local chapter-indexed book catalog
├── workflow_diagram.png        # Auto-generated LangGraph state diagram
├── reading_companion.log       # Execution, tool-call, and latency logs
└── README.md                   # Project documentation
```

## Architecture & Workflow Diagram
![Workflow Diagram](workflow_diagram.png)

### Workflow Explanation
1. **Input Guardrails:** Validates query text and chapter bounds (`>= 1`), blocks prompt injection attempts, and masks sensitive PII (`[REDACTED_EMAIL]`, `[REDACTED_PHONE]`).
2. **Librarian (Planner Agent):** Extracts the normalized book title and classifies the user's intent (`recap`, `reading_time`, `recommendation`, or `unknown`).
3. **Researcher (Worker Agent):** Calls local tools (`lookup_book_chapters`, `calculate_reading_time`) to retrieve chapter-restricted summaries and drafts a response.
4. **Spoiler-Guard (Reviewer Agent — Reflection Loop):** Audits the draft strictly against the user's current chapter limit.
   - **Decision Point:** If approved, the response proceeds to final output filtering. If a spoiler or hallucination is detected, execution routes back to the **Researcher Agent** with specific critique feedback (up to 2 retries).

## Agents and Their Roles
| Agent | Role & Responsibility |
| :--- | :--- |
| **Librarian (Planner)** | Parses natural language queries into structured parameters (`book_title`, `task_type`). |
| **Researcher (Worker)** | Executes external tools, synthesizes chapter-safe summaries, and revises drafts based on reviewer critique. |
| **Spoiler-Guard (Reviewer)** | Performs self-critique/reflection to verify zero post-chapter spoilers or hallucinations appear in the final output. |

## Technologies & AI Tools Used
- **Orchestration:** LangGraph (`StateGraph`, conditional routing, reflection loop)
- **LLM & Structured Outputs:** Google Gemini (`gemini-3.5-flash-lite`) via `langchain-google-genai` & Pydantic
- **Tools & Guardrails:** Python `json`, `re` (PII & prompt injection filtering), and `logging`
- **Development Environment:** Google Colab

## Installation and Setup Instructions
1. Open `Spoiler_Safe_Reader.ipynb` in **Google Colab** (or clone this repository locally).
2. Install the required dependencies:
   ```bash
   pip install langgraph langchain-google-genai pydantic
   ```
3. Obtain a free Gemini API key from **Google AI Studio** (`aistudio.google.com`) and add it to Google Colab **Secrets** under the name `GOOGLE_API_KEY` (with Notebook access enabled).

## How to Run the Project
1. Open `Spoiler_Safe_Reader.ipynb` in Google Colab.
2. Run **Cells 1 through 7** sequentially to initialize the book catalog (`books_database.json`), execution logger, security guardrails, external tools, and LangGraph workflow.
3. Run **Cell 8** to execute the automated test suite covering:
   - Normal query with reading-time calculation and PII masking
   - Invalid input handling (negative chapter number)
   - Spoiler-trap boundary test (asking about Chapter 10 events while on Chapter 3)
   - Security attack test (prompt injection attempt)
4. Inspect the printed output and `reading_companion.log` for execution traces and latency metrics.

## Future Improvements
- Integrate Open Library or Google Books APIs to dynamically fetch metadata and chapter outlines for any ISBN.
- Add semantic vector search (FAISS) for chapter-level chunking of full public-domain EPUBs.
- Build an interactive Streamlit or Gradio front-end for live book club Q&A sessions.
 ## SDAIA Academy GitHub Repository Link
- [GitHub Repository](https://github.com/SDAIAAcademy)
