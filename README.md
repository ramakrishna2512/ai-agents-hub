# 🧠 AI Agents Suite

Five small, single-purpose AI agents, each built around a local LLM (via [Ollama](https://ollama.com/)). No execution, no automation — each agent does exactly one thing well and prints structured output you can read in the terminal.

The idea: instead of one big "AI agent" that tries to do everything, compose small agents that each own one job. Pick the one you need.

| Agent | What it does | Stack |
|---|---|---|
| [`ai-prompt-evaluator`](./ai-prompt-evaluator) | Scores a prompt on clarity, specificity, and constraints, then suggests a better version | Python, Ollama |
| [`ai-prompt-rewriter`](./ai-prompt-rewriter) | Rewrites a prompt for clarity while preserving the original intent | Python, Ollama |
| [`ai-task-clarifier-agent`](./ai-task-clarifier-agent) | Turns a vague idea into a goal, target audience, and concrete steps | Python, Ollama (LLaMA 3.2) |
| [`ai-task-planner`](./ai-task-planner) | Breaks a task into an ordered execution plan with dependencies and risk flags | Python, Ollama |
| [`ai-qa-auditor`](./ai-qa-auditor) | **Flagship.** Turns a feature spec into a prompt-quality review, a security review, automated pytest cases (count-verified via AST), and manual test scenarios | Python, Streamlit, Ollama |

## Why this exists

Most "AI agent" demos are a single `app.py` calling an API. These are intentionally minimal and run fully offline against a local model, so the logic — not the API call — is the point. `ai-qa-auditor` is the exception: it's built with a real modular architecture (service layer, JSON-schema validation, retry logic, structured logging) to show what one of these looks like when it has to be reliable, not just a demo.

## Prerequisites

- Python 3.9+
- [Ollama](https://ollama.com/) installed and running locally
- A pulled Ollama model (`ollama pull llama3` or `ollama pull mistral`, depending on the agent)

## Running an agent

Each subfolder is self-contained with its own README, dependencies, and example output. General pattern:

```bash
cd ai-agents-hub/<agent-name>
pip install -r requirements.txt   # where present
ollama serve
python main.py                    # or: streamlit run app.py (ai-qa-auditor)
```

See each agent's README for exact usage and a sample run.

## Roadmap

- Chain agents together (clarifier → planner → QA auditor) into one pipeline
- Structured JSON output across all agents, not just `ai-qa-auditor`
- Shared `ollama_client.py` instead of one per agent
- Optional web UI for the agents that are currently CLI-only
