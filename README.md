# AI-Research-Assistant
Multi-Agent Research Assistant 
A local-first research workspace with a React glass-style account screen, FastAPI backend, SQLite persistence, LangGraph multi-agent pipeline, Ollama and evidence-aware report exports.

## What's new
- Account registration/sign-in with PBKDF2 password hashing and signed session tokens.
- Per-account persistent research history (SQLite), session reopening and deletion.
- Seven agents: Planner, Researcher, Analyst, Fact Checker, Citation Auditor, Methodology Reviewer and Report Generator.
- Multi-query search, URL de-duplication, simple relevance/authority ranking and optional Tavily integration (`TAVILY_API_KEY`).
- Claim-to-source audit output, source/methodology limitations review.
- More polished ReportLab PDF generation and DOCX/Markdown export.
- Deterministic report-quality metrics and export smoke tests.

## Requirements
- Python 3.12 or 3.13 recommended (3.14 may work depending on wheel availability).
- Node.js 20+ and npm.
- Ollama with `llama3.2` downloaded.
- Internet for search providers.

## Run on Windows
See `START_HERE_WINDOWS.txt` for exact PowerShell commands. Run the backend and frontend in separate terminals. Backend API: `http://127.0.0.1:8000`; frontend: `http://localhost:5173`.

## Optional search provider
Copy `backend/.env.example` to `backend/.env`. Set `TAVILY_API_KEY` to enable Tavily in addition to DDGS. Set a strong `APP_SECRET` before exposing the API beyond localhost. The sample app reads environment variables from the process; load the values in your terminal or install/configure a dotenv loader if using `.env` directly.

## Quality checks
From `backend` with the virtual environment activated:
```powershell
python -m unittest discover -s tests
```
The test suite checks report quality metric calculation and PDF/DOCX file generation. It does not evaluate factual correctness of model output; human review of source pages remains essential.

## Important limitations
- Login is intended for a local/single-machine prototype, not a production internet-facing identity system. Use HTTPS, rate limiting, secret management, stronger session controls and database backups before deployment.
- Search ranking is a lightweight heuristic, not a definitive measure of source quality. Domain suffixes are only weak signals.
- Citation and fact-checking agents compare model-generated claims with retrieved snippets; they do not independently verify full source pages.
- Ollama inference is local; web search requires internet.
