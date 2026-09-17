# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

A portfolio of 10 AI-powered DevOps tools (of 12 planned), each self-contained in its own directory. All tools use **Ollama + Llama 3.2 locally** — zero cloud AI costs.

## Running Projects

**CLI-based projects (01–08):**
```bash
pip install -r requirements.txt
python3 src/<main_script>.py --help
python3 src/<main_script>.py [OPTIONS]
```

**Streamlit dashboard projects (07, 09–10):**
```bash
pip install -r requirements.txt
streamlit run src/app.py   # Project 07
streamlit run app.py       # Projects 09–10
```

**Project 01 only — automated setup:**
```bash
./setup.sh   # Installs Docker, Trivy, Ollama automatically
```

**Project 04 only — tests:**
```bash
pytest tests/
```

## Ollama Integration

All projects call Ollama via `subprocess.run`, not HTTP. This is intentional (no extra dependencies).

```python
result = subprocess.run(
    ["ollama", "run", model, prompt],
    capture_output=True, text=True,
    encoding="utf-8", errors="replace",  # Required for Windows
    timeout=timeout,
)
```

Projects 09–10 have a dedicated `src/ai/ollama_client.py`. Earlier projects inline this call. Always use `encoding="utf-8", errors="replace"` for Windows compatibility.

## Architecture Patterns

**Project structure (newer projects 08–10 follow this):**
```
project/
├── app.py / src/<main>.py   # Entry point
├── config.py                # Loads .env, sets defaults
├── src/
│   ├── agents/              # Parallel AI agents (Project 08)
│   ├── analyzers/           # Analysis modules (Project 09)
│   ├── auditors/            # Security rule modules (Project 10)
│   ├── scanner/             # File discovery (Project 10)
│   ├── ai/ollama_client.py  # Ollama wrapper
│   └── db/                  # DB utilities (Project 09)
├── requirements.txt
└── .env.example
```

**Concurrency:** Project 08 is the only async project — it uses `asyncio.gather()` + `ThreadPoolExecutor` to run 3 AI agents in parallel. All other projects are synchronous.

**Configuration:** Projects 09–10 use `python-dotenv` with a `config.py` that reads from `.env`. Earlier projects use CLI args or hardcoded defaults.

## Per-Project Entry Points

| # | Entry Point | Key Dependencies |
|---|-------------|-----------------|
| 01 | `src/docker_scanner.py` | requests, Trivy (external) |
| 02 | `src/k8s_debugger.py` | requests, kubectl (external) |
| 03 | `src/aws_cost_detective.py` | boto3, requests |
| 04 | `src/github_actions_healer.py` | requests |
| 05 | `src/terraform_generator.py` | requests |
| 06 | `src/incident_commander.py` | psutil |
| 07 | `src/app.py` | streamlit |
| 08 | `src/war_room.py` | rich |
| 09 | `app.py` | streamlit, psycopg2-binary, sqlparse, pandas, python-dotenv |
| 10 | `app.py` | streamlit, pyyaml, python-dotenv |

## Key Conventions

- **Python version:** 3.8+ for projects 01–05; 3.11+ (uses `str | None` union syntax) for 06–10.
- **Dependencies:** Minimize external packages. Prefer stdlib. Each project is isolated — no shared libraries across projects.
- **Graceful degradation:** If Ollama is unavailable, tools continue with limited/no AI output rather than crashing.
- **Demo data:** Each project has a `demo/` folder with example inputs and outputs for testing without live infrastructure.
- **Secrets:** Projects requiring credentials use `.env` (git-ignored) with `.env.example` as template.
