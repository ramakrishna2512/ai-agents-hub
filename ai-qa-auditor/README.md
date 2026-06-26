# 🏢 Enterprise AI QA Auditor

An AI-powered QA assistant that takes a feature description or prompt and generates:

- ✅ Prompt quality review
- ⚠️ Functional gap analysis
- 🔐 Security review
- 🧪 Automated pytest test cases
- 🖐 Manual test scenarios
- ✨ An improved version of the prompt

Built with Python, Streamlit, and [Ollama](https://ollama.com/) (local LLM) using a modular service-based architecture.

> **Note:** This is part of the [AI Agents Suite](../) — it's the most complete agent in the set, built to show enterprise-grade patterns (validation, retries, logging) rather than a quick demo.

## Features

**Prompt analysis** — detects ambiguity, missing validation, incomplete requirements.

**Functional gap detection** — surfaces edge cases, boundary conditions, negative-testing scenarios.

**Security review** — flags input validation risks, injection vulnerabilities, auth gaps, data exposure concerns.

**Automated test case generation** — generates an exact number of pytest cases; the count is verified with Python's `ast` module, and a low temperature keeps output deterministic.

**Manual test scenario generation** — real-world QA scenarios, negative flows, business-logic checks.

**Architecture** — modular service layer, JSON-schema validation, retry mechanism, structured logging, separated config.

## Project structure

```
ai-qa-auditor/
├── app.py
├── config.py
├── services/
│   ├── ollama_client.py
│   └── qa_analyzer.py
├── validators/
│   ├── json_validator.py
│   └── test_case_validator.py
├── utils/
│   └── logger.py
├── logs/
│   └── app.log
├── requirements.txt
└── README.md
```

## Installation

**1. Install Ollama and pull a model**

```bash
# https://ollama.com
ollama pull llama3
ollama run llama3   # verify it works
```

**2. Install Python dependencies**

```bash
pip install -r requirements.txt
```

## Running it

```bash
streamlit run app.py
```

Open `http://localhost:8501`.

## How it works

1. You submit a feature description or prompt.
2. The app builds a structured QA instruction for the model.
3. Ollama returns a structured JSON response.
4. JSON-schema validation checks the response shape.
5. AST validation confirms the exact number of test cases requested.
6. Results render in a structured Streamlit UI.

## Example

**Input:** "Create a REST API for transferring money between bank accounts. The API should take sender account number, receiver account number, and amount."

**Output includes:** missing edge cases, security risks, generated pytest tests, manual test cases, and an improved version of the original prompt.

## Security considerations

- Low temperature for deterministic output
- JSON-schema validation on every response
- AST-based test-count validation
- Retry logic for malformed responses
- Logs kept for an audit trail
- System-prompt design intended to resist prompt injection

## Roadmap

- Docker support
- FastAPI backend option
- CI/CD integration
- Role-based access
- OWASP checklist integration
- Performance testing module
- Standalone prompt-quality scoring

## Disclaimer

This is an AI-powered QA assistant meant to augment QA workflows and requirement analysis — it does not replace human QA validation in production environments.
