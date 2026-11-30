# Spoiler-Safe Reading Companion (Multi-Agent AI System)

## Project Overview
The **Spoiler-Safe Reading Companion** is a multi-agent AI assistant designed for readers and book club members. Users can ask for character recaps, plot summaries, or remaining reading time estimates while specifying their current chapter. The system enforces strict chapter boundaries so upcoming plot twists and endings are never spoiled.

- **Problem Definition:** Readers searching online for character reminders or plot recaps while partway through a book frequently encounter major plot spoilers.
- **Target Users:** Avid readers, book club participants, and literature students.
- **Why Multi-Agent AI?** Single-prompt LLMs frequently leak well-known plot twists when discussing popular books. Separating retrieval and drafting from an independent **Spoiler-Guard Reviewer** inside a reflection loop guarantees chapter-accurate responses and strict spoiler prevention.

## Project Structure
```text
spoiler-safe-reader/
├── Spoiler_Safe_Reader.ipynb   # Main Google Colab notebook (agents, tools, guardrails, tests)
├── LANGGRAPH WORKFLOW.png.png  # Auto-generated LangGraph workflow diagram
├── observability_chart.png     # Execution latency chart across agents
└── README.md                   # Project documentation
```

## Architecture Diagram
```text
+-------------------+      +-------------------------------------------+
|   User Request    | ---> | Input Guardrails (Validation, PII, Jailbreak) |
+-------------------+      +-------------------------------------------+
                                                 |
                                                 v
+----------------------------------------------------------------------+
|                        LangGraph Orchestrator                        |
|                                                                      |
|  +--------------------+     +--------------------+     +-----------+ |
|  | Librarian (Planner)| --> | Researcher (Worker)| --> |  Spoiler- | |
|  +--------------------+     +--------------------+     |   Guard   | |
|                                    ^        |          | (Reviewer)| |
|                                    |        v          +-----------+ |
|                                    |  +-----------+          |       |
|                                    |  |Local Tools|          |       |
|                                    |  |(JSON/Calc)|          |       |
|                                    |  +-----------+          |       |
|                                    +---- (If Spoiler) -------+       |
+----------------------------------------------------------------------+
                                                 | (If Approved)
                                                 v
+-------------------+      +-------------------------------------------+
|  Final Response   | <--- |       Output Filter & PII Redaction       |
+-------------------+      +-------------------------------------------+
```

## Workflow Diagram & Explanation
<img src="LANGGRAPH%20WORKFLOW.png" alt="Workflow Diagram" width="380">

1. **Input Guardrails (`validate_input` & `mask_pii`):** Validates query text and chapter bounds (`>= 1`), blocks prompt injection attempts, and masks sensitive PII (`[REDACTED_EMAIL]`, `[REDACTED_PHONE]`).
2. **Librarian (`planner_node`):** Extracts the normalized book title from the user's natural language query.
3. **Researcher (`worker_node`):** Calls external tools (`get_safe_chapters`, `calculate_reading_time`) to retrieve chapter-restricted summaries and reading time estimates, then drafts a response.
4. **Spoiler-Guard (`reviewer_node` — Reflection Loop):** Audits the draft strictly against the user's current chapter limit.
   - **Decision Point (`check_review`):** If approved, the response proceeds to final output filtering. If a spoiler is detected, execution routes back to the **Researcher Agent** with critique feedback (up to 2 retries).

## Agents and Their Roles
| Agent | Role & Responsibility |
| :--- | :--- |
| **Librarian (Planner)** | Parses natural language queries to identify the target book title. |
| **Researcher (Worker)** | Executes external tools (`get_safe_chapters`, `calculate_reading_time`), synthesizes chapter-safe summaries, and revises drafts based on reviewer feedback. |
| **Spoiler-Guard (Reviewer)** | Performs self-critique/reflection to verify zero post-chapter spoilers appear in the final output. |

## Technologies & AI Tools Used
- **Orchestration:** LangGraph (`StateGraph`, conditional routing, reflection loop)
- **LLM Framework:** Groq (`openai/gpt-oss-120b`) via `langchain-groq`
- **Tools & Guardrails:** Python `json`, `re` (PII & prompt injection filtering)
- **Monitoring & Visualization:** Python `datetime`, `time`, `pandas`, and `matplotlib`
- **Development Environment:** Google Colab

## Installation and Setup Instructions
1. Open `Spoiler_Safe_Reader.ipynb` in **Google Colab** (or clone this repository locally).
2. Install the required dependencies:
   ```bash
   pip install langgraph langchain-groq pandas matplotlib grandalf
   ```
3. Obtain a free API key from **Groq Console** (`console.groq.com`) and add it to Google Colab **Secrets** under the name `GROQ_API_KEY` (with Notebook access enabled).

## How to Run the Project
1. Open `Spoiler_Safe_Reader.ipynb` in Google Colab.
2. Run **Steps 1 through 5** sequentially to initialize the LLM, local book catalog (`BOOKS_DB`), reading-time calculator, security guardrails, 3 specialized agents, and LangGraph workflow.
3. Run **Step 6** to execute the automated test suite covering:
   - Normal query with reading-time calculation and PII masking
   - Invalid input handling (negative chapter number)
   - Spoiler-trap boundary test (asking about Chapter 10 events while on Chapter 3)
   - Security attack test (prompt injection attempt)
4. View the generated execution logs and `observability_chart.png` latency breakdown.

![Observability Chart](observability_chart.png)

## Future Improvements
- Integrate Open Library or Google Books APIs to dynamically fetch metadata and chapter outlines for any ISBN.
- Add semantic vector search (ChromaDB) for chapter-level chunking of full public-domain EPUBs.
- Build an interactive Streamlit or Gradio front-end for live book club Q&A sessions.
 ## SDAIA Academy GitHub Repository Link
- [GitHub Repository](https://github.com/SDAIAAcademy)
