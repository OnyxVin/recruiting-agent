# PRD: Recruiting Agent System

## Problem Statement

Small contingency recruiting agencies spend significant time manually sourcing, evaluating, and reaching out to candidates for each new role. Each search requires querying an existing candidate pool, going external when that pool falls short, evaluating dozens of profiles, and crafting personalized outreach — all done manually. This doesn't scale beyond a handful of concurrent searches and introduces inconsistency in how candidates are evaluated and approached.

## Solution

A three-stage AI agent system operated through Claude Code (VS Code terminal), with the human recruiter as the orchestrator between stages:

- **Stage 1 — RAG Agent:** Queries the existing Supabase candidate database the moment a new role opens. Surfaces matching candidates with relevance scores via semantic search. If results are sufficient, skip to Stage 3.
- **Stage 2 — Profile Scraper Agent:** Goes external when the database comes up short. Scrapes candidate profiles from LinkedIn using joeyism/linkedin_scraper with a dedicated secondary LinkedIn account. Outputs structured profile data and feeds new profiles into the database.
- **Stage 3 — Outreach Agent:** Takes the curated candidate list, runs each candidate through a three-judge LLM panel (CEO, Hiring Manager, HR Director), scores and ranks them, then generates personalized outreach messages ready to be loaded into Zoho Recruit.

## User Stories

1. As a recruiter, I want to input a new role in plain English so that I can kick off a candidate search without filling out a form.
2. As a recruiter, I want Stage 1 to query my existing candidate database so that I can surface candidates I've already collected before spending scraping quota on new ones.
3. As a recruiter, I want candidate profiles stored as semantic embeddings so that a search for "CRM experience" surfaces candidates who list "Salesforce" or "HubSpot."
4. As a recruiter, I want to manually decide whether Stage 1 results are sufficient so that I control when scraping quota is spent.
5. As a recruiter, I want Stage 2 to scrape LinkedIn profiles using a dedicated secondary account so that my personal LinkedIn account is never at risk.
6. As a recruiter, I want the scraper to skip candidates already in the database so that scraping quota is used only on net-new candidates.
7. As a recruiter, I want scraped profiles stored in Supabase automatically so that every search builds the database for future searches.
8. As a recruiter, I want each candidate evaluated by three AI judges so that I get a multi-dimensional fit score rather than a single-model opinion.
9. As a recruiter, I want Richard Calloway (CEO, 57) to evaluate strategic fit and long-term value so that I understand the candidate's executive-level appeal.
10. As a recruiter, I want Sarah Chen (Hiring Manager, 38) to evaluate whether the candidate can do the job within 90 days so that I understand practical role fit.
11. As a recruiter, I want Marcus Webb (HR Director, 44) to evaluate employment history red flags and culture fit so that I catch risk signals before outreach.
12. As a recruiter, I want each judge to provide a 1–10 score and a one-line rationale so that I can quickly understand why a candidate ranked where they did.
13. As a recruiter, I want candidates ranked by equal-weighted average of the three judge scores so that the final list reflects balanced evaluation.
14. As a recruiter, I want low-scoring candidates flagged rather than hidden so that I retain final say on who gets contacted.
15. As a recruiter, I want outreach messages to be short, punchy, and professional so that they don't read as automated or generic.
16. As a recruiter, I want outreach messages to never contain em dashes so that they don't reveal AI generation.
17. As a recruiter, I want each message personalized using the candidate's role, skills, and opportunity fit so that each message feels individually written.
18. As a recruiter, I want every message to end with "Would you be open to a brief conversation?" so that the ask is consistent and soft.
19. As a recruiter, I want completed outreach messages saved directly to Zoho Recruit against each candidate record so that I have one place to review and send.
20. As a recruiter, I want the system to process one role at a time so that candidate pools don't get mixed across concurrent searches.
21. As a recruiter, I want Zoho Recruit to be the ATS integration starting point so that I can use it on the free tier during the build phase.
22. As a recruiter, I want the system to operate entirely through Claude Code in VS Code so that I don't need a separate UI or dashboard.
23. As a recruiter, I want the scraper to use a dedicated secondary LinkedIn account so that no personal account accumulates suspicious activity.
24. As a recruiter, I want the judge scoring threshold to be calibrated after live searches so that the cutoff reflects real-world data rather than assumptions.
25. As a recruiter, I want all intermediate files stored in `.tmp/` and all deliverables in Zoho Recruit so that nothing important lives only on my local machine.

## Implementation Decisions

- **Framework:** WAT — workflows in `workflows/`, tools in `tools/`, orchestration via Claude Code
- **Build order:** Stage 2 first, Stage 1 second, Stage 3 third
- **Concurrency:** One active role search at a time
- **Database:** Supabase + pgvector for candidate storage and semantic search
- **Candidate record fields:** name, contact info, title, company, location, years of experience, full profile text blob, vector embedding, LinkedIn URL, source, date added
- **Duplicate handling:** Skip if LinkedIn URL already exists in the database
- **Primary scraper:** joeyism/linkedin_scraper (Playwright, Python)
- **Account strategy:** Dedicated secondary LinkedIn account (real identity, not fake)
- **Three LLM judges:**
  - Richard Calloway (CEO, 57) — strategic fit and long-term value
  - Sarah Chen (Hiring Manager, 38) — can-do-the-job-in-90-days fit
  - Marcus Webb (HR Director, 44) — employment history red flags and culture fit
- **Scoring:** 1–10 per judge, one-line rationale per judge, equal-weighted average for final rank
- **Message constraints:** Short, punchy, professional, corporate tone; no em dashes; CTA = "Would you be open to a brief conversation?"
- **Output destination:** Zoho Recruit via API (write access required)
- **ATS:** Zoho Recruit free tier first; other ATS integrations deferred

## Testing Decisions

Test external behavior only — given inputs, verify outputs meet spec. No unit tests for internal helpers.

| Area | What to verify |
|------|----------------|
| Stage 1 (RAG) | Semantic search returns relevant candidates for a plain-English role query |
| Stage 2 (Scraper) | Scraper returns a valid structured candidate record; duplicate skip works correctly |
| Stage 3 — Judges | Each judge returns a score 1–10 with non-empty rationale; equal-weighted average computed correctly |
| Stage 3 — Messages | No em dashes present; message ends with correct CTA |
| Zoho integration | Candidate record created and outreach message attached successfully via API |

## Out of Scope

- Product UI or dashboard
- Fully autonomous pipeline without human judgment gates
- Multi-role parallel processing
- ATS integrations beyond Zoho Recruit
- Outreach auto-send (messages are drafted, not sent)
- Scraping sources beyond LinkedIn
- Email sending infrastructure
- LinkedIn Sales Navigator
- Fabricated or fake LinkedIn accounts
