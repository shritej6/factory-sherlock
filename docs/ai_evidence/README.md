# AI evidence

This directory is the AI use record that the CS3320 project brief requires. It
documents how AI assistance was used, what was accepted, revised, or rejected,
and how each outcome was verified. Nothing here is a transcript export; each
entry is an annotated record that I can explain and defend.

## Tools used

| Tool | Provider | Use |
|------|----------|-----|
| Claude Code (Claude Fable 5.1) | Anthropic | Repository scaffolding, schema design proposals, backend and query implementation, front-end implementation, documentation drafting, test generation, review passes |

I also used the tool as a reference, in the same way as documentation: to look
up how a library or a MySQL feature works. While I built the React interface, I
used it to learn how the front-end tools work and how to use them.

No passwords, keys, connection strings, or personal data were shared with any
AI tool. Secrets are placeholders in `.env.example` and real values live only in
the untracked `.env`.

## Verification approach

Every AI proposal was treated as a draft. Verification took one of these forms,
and each record names which one applied:

1. Executed against MySQL 8.4 (migrations, seed, queries, API smoke tests).
2. Covered by an automated test under `backend/tests`, `frontend/src`, or `frontend/e2e`.
3. Compared with course concepts (normalization, keys, constraints, transactions).
4. Read line by line and rewritten where the intent was unclear.

## Contents

- [ai-use-record.md](ai-use-record.md): the use record. Each row gives the stage, tool, task, recommendation, affected component, decision (accepted, revised, or rejected), verification, and lesson learned. Responsible student: Shritej Gunda (solo project).
- [conversations/](conversations): five annotated conversation sequences, as the brief requires (three to five, covering at least three project areas, with at least one accepted, one substantially revised, and one rejected suggestion):

| # | Conversation | Project area | Outcome |
|---|--------------|--------------|---------|
| 1 | [Schema design and normalization](conversations/01-schema-and-normalization.md) | Database design | Accepted after review |
| 2 | [Simulation engine and the state machine revision](conversations/02-simulation-state-machine-revision.md) | Back end and simulation | Substantially revised |
| 3 | [Rejected Alembic downgrade](conversations/03-migration-downgrade-rejected.md) | Migrations | Rejected and replaced |
| 4 | [ORM aggregation that disagreed with raw SQL](conversations/04-quality-summary-orm-bug.md) | Back end and SQL | Revised |
| 5 | [Local MySQL setup and a misleading client default](conversations/05-environment-and-client-defaults.md) | Environment and setup | Revised |

## Rules for this directory

- Record only interactions that affected a decision or an implementation.
- Never paste secrets, even in redacted form.
- The student annotations were drafted with Claude Code in ASD-STE100 style from the facts in each conversation (row 53 of the use record). I checked each statement against the record and the code, and I can explain each one.
- If a record cannot be defended in a lab session, it is removed and the component is reworked until it can.
