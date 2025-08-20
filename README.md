LangGraph Multi-Agent / CrewAI Examples
======================================

Hands‑on mini lab showing how to build, extend, and reason about small autonomous (or semi‑autonomous) AI agents using the CrewAI framework (with LangGraph-style concepts: structured flows, task orchestration, and tool use). The notebooks walk from a single LLM prompt → encapsulated Agent → Task orchestration → custom Tool integration & iterative refinement.

Contents
--------
1. Key Features
2. What You Will Learn
3. Project Structure
4. Quick Start (Python environment + run)
5. Running the Notebooks
6. Core Concepts Explained
7. Extending (Add agents, tools, memory, evaluation)
8. Troubleshooting
9. Next Ideas / Roadmap

1. Key Features
---------------
- Minimal, focused examples (no large scaffolding).
- Uses `crewai` with Gemini Flash model (replaceable with OpenAI, Anthropic, etc.).
- Demonstrates: Agent definition, Task objects, Crew orchestration.
- Custom Tool example (`ReplaceJargonsTool`) showing how to augment agent reasoning.
- Clean separation of concerns: model config, agent goals, task instructions, tools.

2. What You Will Learn
----------------------
By exploring notebooks + code you can learn:
- LLM selection & temperature control (`LLM(model=..., temperature=...)`).
- Agent design: role, goal, backstory—why these improve prompting.
- Task design: writing clear `description` + `expected_output` for deterministic results.
- Crew orchestration: bundling agents & tasks and calling `crew.kickoff()`.
- Tooling: building a synchronous custom tool (`BaseTool`) and injecting into an Agent.
- Prompt hygiene: expanding abbreviations, controlling verbosity.
- Iterative enhancement: starting from a naive Agent and layering capabilities.
- Environment management & secret handling with `.env`.
- Extensibility patterns similar to LangGraph node/edge thinking (agents ≈ nodes, tasks ≈ edges of execution).

3. Project Structure
--------------------
```
main.py                # Simple entry script placeholder
Agent1.ipynb           # Intro: basic LLM + single agent + simple task
Agent2.ipynb           # Adds custom tool for jargon replacement
Agent3.ipynb           # (Reserved for further multi-agent orchestration)
Agent4.ipynb           # (Reserved / experimentation)
pyproject.toml         # Project metadata + dependency (crewai)
requirements.txt       # Empty (can be used if not using pyproject/uv)
uv.lock                # Lockfile (created by uv/pip, ensures reproducibility)
.env                   # NOT committed; place API keys (e.g. GEMINI_API_KEY)
```

4. Quick Start
--------------
Prerequisites: Python 3.10 or 3.11 (project pins <3.12). Obtain an API key for the Gemini model (or adjust to provider you have).

Clone & setup (PowerShell):
```powershell
git clone https://github.com/RajendraRkumar/LangGraph-Multi-Agent.git
cd LangGraph-Multi-Agent
python -m venv .venv
./.venv/Scripts/Activate.ps1
pip install --upgrade pip
pip install crewai[tools] python-dotenv
```

Create `.env`:
```
GEMINI_API_KEY=your_key_here
```

Run a quick smoke test:
```powershell
python main.py
```

5. Running the Notebooks
------------------------
1. Activate the virtual environment.
2. Install Jupyter (if you don’t already have it):
	```powershell
	pip install notebook
	```
3. Launch:
	```powershell
	jupyter notebook
	```
4. Open `Agent1.ipynb`, run cells top → bottom. Then proceed to `Agent2.ipynb` to see tool integration.

Switching Model Providers:
- Replace `model="gemini/gemini-2.0-flash"` with an alternative supported by CrewAI, and ensure corresponding env vars / API keys exist.

6. Core Concepts Explained
--------------------------
LLM: Wrapper around the underlying foundation model. Temperature tunes creativity.

Agent: Encapsulates a role (e.g., "Email Assistant"), a goal (optimization target), a backstory (context to shape system prompt), optional tools, plus the chosen LLM.

Task: Concrete instruction the Agent performs. Good tasks specify: context, transformation, constraints, expected output shape.

Crew: Orchestrator that groups agents + tasks and manages execution order (`crew.kickoff()`). Think of it like a small directed workflow graph.

Tool: Deterministic function accessible to an Agent to enrich reasoning or provide external data (search, retrieval, transformations).

7. Extending the Project
------------------------
Ideas:
- Multi-Agent Pipeline: Add a Reviewer Agent to critique and refine the Email Assistant output.
- Memory / Context: Cache previous outputs in a vector store and feed relevant snippets to later tasks.
- Evaluation: Add a small script to auto-score outputs against style / clarity heuristics.
- CLI Wrapper: Turn tasks into commands (e.g., `python -m crew email --input draft.txt`).
- Observability: Log structured runs (JSON) for later analysis.

Minimal Multi-Agent Example Sketch:
```python
from crewai import Agent, Task, Crew

writer = Agent(role="Writer", goal="Draft a concise email", backstory="Specialist in succinct business writing", llm=llm)
reviewer = Agent(role="Reviewer", goal="Improve tone and clarity", backstory="Senior editor", llm=llm)

draft_task = Task(description="Draft an email announcing the sprint demo.", agent=writer, expected_output="Short professional email")
review_task = Task(description="Polish the draft for tone and clarity.", agent=reviewer, expected_output="Refined final email")

crew = Crew(agents=[writer, reviewer], tasks=[draft_task, review_task])
result = crew.kickoff()
```

8. Troubleshooting
------------------
Issue: Authentication / 401 errors.
Fix: Confirm API key in `.env`; restart kernel after adding.

Issue: Model name not found.
Fix: List supported models in CrewAI docs; adjust `LLM(model=...)`.

Issue: Tool not invoked.
Fix: Ensure tool object passed via `tools=[my_tool]` and its description is clear; sometimes reasoning selects tools based on desc.

Windows Line Endings Warnings:
Git may show CRLF notices—harmless. Commit normalization can be enforced with `.gitattributes` if desired.

9. Next Ideas / Roadmap
-----------------------
- Add LICENSE (MIT) & badge set.
- Expand `Agent3.ipynb` to show branching or feedback loops.
- Add evaluation harness measuring clarity or reading level.
- Provide script entry points (packaging via `pyproject.toml`).
- Integrate retrieval (documents → context) for knowledge-grounded rewriting.

Contributing
------------
Feel free to fork and open PRs for additional agent patterns, new tools, or evaluation recipes.

License
-------
TBD (add a LICENSE file—MIT recommended for openness).

Acknowledgments
---------------
Built using CrewAI and inspiration from graph-based orchestration patterns (LangGraph-like thinking) to encourage modular, inspectable agent systems.

