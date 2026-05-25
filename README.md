# Investment Research Platform

A structured research pipeline that converts public filings and disclosures into actionable investment analysis deliverables.

## What it does

This repository runs a full research workflow for public companies:

| Phase | Output | Description |
|---|---|---|
| 1 | `phase1_ingestion_report.md` | Document inventory, coverage assessment, missing context report |
| 2 | `phase2_dossier.md` | Deep research dossier with risks, contradictions, and gap analysis |
| 3 | `phase3_analyst_brief.md` | Concise analyst brief summarizing the main findings |
| 4 | `phase4_financial_model.md` | Extracted financial model from XBRL disclosures |

## Quick start

```bash
# 1. Clone and install
git clone <repo>
cd final_platform
pip install -r requirements.txt

# 2. Configure the environment
cp .env.example .env
# Edit .env and add your ANTHROPIC_API_KEY

# 3. Run the pipeline for a company
python run_pipeline.py --ticker SOC
python run_pipeline.py --ticker AKSO
```

Generated outputs are stored in `outputs/{TICKER}/`.

## Project structure

- `run_pipeline.py` — main entry point for the research workflow
- `ingestion/` — fetchers, chunking, audit, and report generation
- `retrieval/` — document retrieval engine for focused research queries
- `dossier/` — risk, contradiction, gap, and verdict analysis
- `brief/` — analyst brief generation
- `financial_model/` — XBRL extraction and financial model building
- `models/router.py` — centralized interface for the analysis engine

## Design principles

- Evidence-driven: every claim in generated outputs is tied to a source chunk.
- Research-first: analysis prioritizes risks, inconsistencies, and information gaps.
- Modular: ingestion, retrieval, analysis, and summary are separated into reusable components.
- Lightweight infrastructure: retrieval runs locally in memory without external vector databases.

## Supported data sources

- **Sable Offshore (SOC)** — SEC EDGAR filings, including 10-K, 10-Q, 8-K, and proxy statements
- **Aker Solutions (AKSO)** — Oslo Børs disclosures, company IR web content, and public filings

## Requirements

- Python 3.11+
- `pip install -r requirements.txt`
- `.env` with a valid `ANTHROPIC_API_KEY`
- Internet access for public document fetches

## Notes

- Outputs are intended as research drafts and should be reviewed before use in investment decisions.
- The project is designed for proof-of-concept research workflows, not production trading systems.
- A separate scaling design is described in `scaling/architecture.md`.
