# CLAUDE.md: claimsense-crewai

Rules for any AI coding assistant working in this repository.

## How we build
- Work phase by phase. Do not start the next phase until the current one is verified.
- Before writing code for a phase, write a 5-bullet plan (goal, files to change, approach, tests that prove it, risks) and wait for approval.
- A phase is done only when `pytest` passes, locally and in CI once CI exists. Never skip, delete or weaken a test to get a green run.
- Keep changes small: one phase, one concern per commit.

## Honesty rules
- Never invent benchmark numbers, accuracy figures, latencies or costs. Every number in code, docs or commit messages must come from a recorded run, with the command that produced it.
- If something has not been run or measured, say so plainly: "not yet measured".
- Use synthetic data only. Never commit real personal data, customer data or secrets; keep secrets in `.env`, which git ignores.

## Repository map
- `src/claimsense/`: Application package
- `src/claimsense/agents/`: The four CrewAI agents
- `src/claimsense/schemas/`: Typed Pydantic schemas passed between agents
- `tests/`: Unit and workflow tests

## Commands
- Test: `pytest -q`
- Setup instructions are added in Phase 1.
