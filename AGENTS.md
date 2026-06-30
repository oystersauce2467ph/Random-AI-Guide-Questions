# AGENTS.md

> Instructions and persistent memory for AI coding agents (Kiro, Claude, Copilot, Cursor, etc.) working in this repository.
> This file follows the open [agents.md](https://agents.md) convention. Read it fully before acting.

## Project Overview

**Random-AI-Guide-Questions** is a knowledge repository for collecting, organizing, and answering AI-related guide questions and the conversations that produce them. It doubles as a **persistent memory store** so that AI agents can recall prior chat history, decisions, and context across sessions.

- **Type:** Documentation / knowledge base (no build step, no runtime).
- **Primary content:** Markdown notes, Q&A guides, and a chronological conversation log.
- **Goal:** Make every session resumable — an agent should be able to read this file and `SKILLS.md` and immediately know what has been discussed and decided.

## Repository Structure

```
Random-AI-Guide-Questions/
├── AGENTS.md      # This file — agent instructions + chat-history memory log
├── SKILLS.md      # Reusable skills agents should apply (incl. the memory skill)
└── README.md      # Human-facing project description
```

## How Agents Should Work Here

1. **Load memory first.** At the start of every session, read the `## Conversation Memory Log` section below and the `SKILLS.md` file. Treat both as authoritative context.
2. **Record as you go.** When a meaningful decision, request, or answer happens, append a new dated entry to the `## Conversation Memory Log` (see the entry template). Never delete past entries — memory is append-only.
3. **Keep it human-readable.** Use plain Markdown, short bullet points, and ISO dates (`YYYY-MM-DD`).
4. **Stay scoped.** This repo is documentation only. Do not add build tooling, dependencies, or code unless explicitly asked.
5. **Cite sources** when an answer comes from the web, and prefer official documentation.

## Conventions

- **Dates:** ISO 8601 (`YYYY-MM-DD`).
- **Headings:** Sentence-style, one `#` H1 per file.
- **Commits:** Conventional Commits style — e.g. `docs: add memory entry for 2026-06-30`.
- **Branches:** Never commit directly to `main`; use a feature branch and open a PR.

## Conversation Memory Log

This is the append-only chat-history memory. Newest entries go at the top. Use the template for every new entry.

### Entry template

```
### YYYY-MM-DD — <short title>
- **Topic:** <what the conversation was about>
- **Request:** <what the user asked for>
- **Decisions / Outcome:** <what was decided or delivered>
- **Open items:** <anything pending, or "none">
```

---

### 2026-06-30 — Set up persistent memory system
- **Topic:** Bootstrapping the repository's AI memory.
- **Request:** "Generate a fully functional Skills md and agents md to remember all our chat history in this GitHub repository."
- **Decisions / Outcome:** Created `AGENTS.md` (this file) with project overview, working rules, conventions, and an append-only Conversation Memory Log. Created `SKILLS.md` defining the `chat-history-memory` skill plus supporting Q&A and research skills. The repo previously contained only a title-only `README.md` and a single "Initial commit".
- **Open items:** none.
