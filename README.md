# 35-Day AI Data Engineering Portfolio Builder

A CLI tool that generates one self-contained project folder per execution,
tracking progress across a structured 35-day engineering roadmap.

## Usage

```bash
# Generate the next day's project
python run_day.py

# Check current progress
python run_day.py --status

# Reset to day 1 (does not delete existing folders)
python run_day.py --reset
```

Each run creates a `code_day_<N>` folder containing production-ready
code, tests, configuration, and documentation for that day's topic.

## What Gets Built

| Phase | Days | Repository Theme |
|-------|------|-----------------|
| 1 | 1–7 | MCP Server + Enterprise Connectivity |
| 2 | 8–14 | Snowflake Cortex + dbt Pipeline |
| 3 | 15–21 | Advanced RAG Engine |
| 4 | 22–28 | Agentic Workflows (LangGraph) |
| 5 | 29–35 | LLMOps + Production Infrastructure |

## Audit Hook

Every generated folder is scanned before the run completes.
The audit checks for:

- Phrases that suggest machine-generated origin
- Placeholder PII (test SSNs, example emails)
- Narrating comments that add no technical value

If violations are found, the run fails and lists the exact lines
to fix before committing.

## State Tracking

Progress is stored in `.portfolio_state.json` (git-ignored).
The file records which day to run next and a timestamped history
of completed days.

## Project Structure

```
run_day.py              — CLI entry point
days/                   — per-day generator modules (day_01.py … day_35.py)
hooks/audit_hook.py     — post-generation content scanner
.portfolio_state.json   — progress tracker (auto-created, git-ignored)
code_day_1/ … code_day_35/  — generated output folders
```
