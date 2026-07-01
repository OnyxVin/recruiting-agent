# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose

This is an automated recruiting agent built on the WAT framework (Workflows, Agents, Tools). It automates sourcing, screening, outreach, and tracking of candidates using Python tools and Google Sheets as the primary data layer.

The parent directory `D:\Claude Code\Automation\CLAUDE.md` contains the full WAT framework operating instructions — read it to understand how to operate as an agent in this system.

## Infrastructure

**Credentials in place:**
- `token.json` — Google OAuth token (grants access to Sheets, Drive, Gmail on behalf of the user)
- `.env` — API keys and secrets (create if missing; never commit)

**Primary data layer:** Google Sheets (all candidate data, pipeline state, and outputs live here — not local files)

## Conventions for This Agent

**Tool scripts** (`tools/`) follow this naming pattern:
- `fetch_*.py` — pull data from external sources (job boards, LinkedIn, APIs)
- `screen_*.py` — evaluate or score candidates
- `enrich_*.py` — append data to existing records
- `send_*.py` — outreach (email, messages)
- `sync_*.py` — push data to Google Sheets or other cloud targets

Each tool script must be runnable standalone (`python tools/fetch_candidates.py`) and accept arguments via CLI flags or a config dict at the top of the file.

**Workflows** (`workflows/`) are Markdown SOPs named after the recruiting stage they cover (e.g., `source_candidates.md`, `screen_resumes.md`, `send_outreach.md`). Each workflow specifies: objective, inputs, which tools to call in sequence, expected outputs, and known edge cases.

## Running Tools

```bash
# Run any tool directly
python tools/<script_name>.py

# Check for missing dependencies
pip install -r requirements.txt   # if requirements.txt exists

# Environment variables
# Copy .env.example to .env and fill in keys (if .env.example exists)
```

## Key Decisions

- **No local candidate database** — Google Sheets is the source of truth. Tools read from and write to specific sheet tabs.
- **Stateless tools** — each script reads its inputs fresh on every run; no persistent local state between runs.
- **Before rerunning a tool that makes API calls or sends outreach**, confirm with the user — these have real-world side effects and may cost credits or send duplicate messages.
