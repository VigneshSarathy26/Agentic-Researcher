# Agentic Researcher

## Agent Workflow
- **Receives a research question:** The system starts with a user-provided question or topic, which becomes the central focus for the workflow.
- **Planner LLM decomposes into sub-queries:** A large language model (LLM) agent analyzes the question and breaks it down into manageable sub-questions or search queries, enabling targeted information retrieval.
- **Search tools fetch web results:** Automated search tools (like Tavily and Serper) execute the planned queries, retrieving relevant web pages and documents without human intervention.
- **Scraper extracts clean text:** Scraping modules process the fetched sources, extracting readable and structured text for downstream synthesis.
- **Synthesizer LLM merges findings:** Another LLM agent reviews all extracted information, synthesizes key points, and drafts a coherent, structured report.
- **Critic agent fact-checks and refines:** A dedicated agent reviews the synthesized report, checks for factual accuracy, consistency, and completeness, and suggests improvements.
- **Produces a structured report:** The final output is a well-organized report, optionally including citations, PDF export, and support for follow-up Q&A.

## Tech Stack
- **LangChain / LangGraph:** Used to build, orchestrate, and manage the agent workflow, enabling modular and composable agent logic.
- **OpenAI / Claude API:** Provides access to advanced LLMs for planning, synthesis, and critique, powering the intelligence behind each agent.
- **Tavily Search:** Enables automated, high-quality web search for up-to-date information retrieval.
- **Python:** The main programming language for all agents, tools, and workflows, ensuring flexibility and rich ecosystem support.
- **FastAPI:** Serves as the web framework for exposing API endpoints, allowing integration with external applications and user interfaces.
- **Chroma:** A vector database for storing, indexing, and retrieving embeddings of documents and search results, supporting semantic search and memory.

## Agentic Patterns
- **ReAct loop:** Agents alternate between reasoning (thinking about the next step) and acting (executing a tool or operation), enabling dynamic, iterative problem-solving.
- **Tool use:** Agents leverage specialized tools (search, scraping, synthesis, critique) to accomplish tasks, rather than relying solely on LLMs.
- **Self-critique:** Agents review their own outputs, fact-check, and refine results to improve reliability and quality.
- **Multi-step planning:** The workflow is broken into multiple stages (planning, searching, synthesizing, critiquing, reporting), each handled by a dedicated agent for modularity and clarity.

## Stretch Goals
- **Citation tracking:** Automatically record and reference sources used in the report, improving transparency and trustworthiness.
- **PDF export:** Generate downloadable PDF versions of the structured report for easy sharing and archiving.
- **Follow-up Q&A over the report:** Allow users to ask additional questions based on the generated report, leveraging the agentic system for deeper exploration.

 
## Getting Started

### 1. Clone the repository
```bash
git clone <repo-url>
cd Agentic-Researcher
```

### 2. Set up Python environment
Create a virtual environment and activate it:
```bash
python -m venv .venv
source .venv/bin/activate   # On Linux/Mac
.venv\Scripts\activate     # On Windows
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure API keys
Set your OpenAI, Claude, and Tavily API keys in environment variables or config files (see config/dev.yaml).

### 5. Run the FastAPI app
```bash
uvicorn app.api.v1.research:app --reload
```

### 6. Start using the agent
- Submit a research question via the API endpoint (see app/api/v1/research.py).
- The agent will plan, search, synthesize, critique, and return a structured report.

---
For development, add your own agents, tools, and workflows in the respective folders. See the README and code comments for guidance.
