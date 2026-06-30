# SKILLS.md

> Reusable skills for AI agents working in **Random-AI-Guide-Questions**.
> Each skill has a trigger (when to use it), steps (how to do it), and an output contract (what it produces).
> Pair this file with `AGENTS.md`, which holds the persistent chat-history memory.

## How to use this file

1. At session start, scan the **Skill index** below.
2. When the user's request matches a skill's **trigger**, follow that skill's **steps**.
3. Skills are composable — the `chat-history-memory` skill runs alongside almost everything else.

## Skill index

| Skill | Use it when… |
|-------|--------------|
| [`chat-history-memory`](#skill-chat-history-memory) | Any meaningful request, decision, or answer needs to be remembered across sessions. |
| [`answer-guide-question`](#skill-answer-guide-question) | The user asks an AI/tech "guide question" to be answered and saved. |
| [`research-and-cite`](#skill-research-and-cite) | An answer needs current or external information from the web. |
| [`session-recap`](#skill-session-recap) | The user (or a new agent) asks "what have we discussed so far?". |

---

## Skill: chat-history-memory

**Purpose:** Persist conversation history so any agent can resume context later. This is the core memory skill for this repo.

**Trigger:**
- A new session starts, OR
- A meaningful request, decision, answer, or change happens during a session.

**Steps:**
1. Open `AGENTS.md` and locate the `## Conversation Memory Log` section.
2. Add a **new entry at the top** of the log (newest-first) using the entry template:
   ```
   ### YYYY-MM-DD — <short title>
   - **Topic:** ...
   - **Request:** ...
   - **Decisions / Outcome:** ...
   - **Open items:** ...
   ```
3. Use today's date in ISO format. If multiple entries share a date, keep the most recent at the top.
4. **Never edit or delete prior entries** — the log is append-only.
5. Commit with a message like `docs: add memory entry for <date>`.

**Output contract:** A new, dated, append-only entry in `AGENTS.md`'s Conversation Memory Log.

---

## Skill: answer-guide-question

**Purpose:** Answer an AI/tech guide question clearly and archive it.

**Trigger:** The user poses a question they want answered and kept for reference.

**Steps:**
1. Answer concisely and accurately. If the topic may have changed recently, invoke `research-and-cite`.
2. Save the Q&A under a `guides/` folder (create it if needed) as `guides/<slug>.md`, formatted as:
   ```
   # <Question>
   **Asked:** YYYY-MM-DD

   ## Answer
   <clear answer>

   ## Sources
   - [title](url)   <!-- omit if none -->
   ```
3. Run `chat-history-memory` to log that the question was answered.

**Output contract:** A clear answer in chat + a saved `guides/<slug>.md` + a memory-log entry.

---

## Skill: research-and-cite

**Purpose:** Provide accurate, current answers backed by sources.

**Trigger:** A question depends on up-to-date facts, versions, pricing, or anything outside reliable static knowledge.

**Steps:**
1. Search the web; prefer official documentation over blogs.
2. Cross-reference at least two sources when the claim is non-trivial.
3. Paraphrase rather than quote; include inline links as `[description](url)`.
4. Note the date the information was retrieved.

**Output contract:** An answer with cited, dated sources.

---

## Skill: session-recap

**Purpose:** Summarize prior context for the user or a fresh agent.

**Trigger:** Someone asks what has been discussed, decided, or is still open.

**Steps:**
1. Read the `## Conversation Memory Log` in `AGENTS.md`.
2. Produce a short summary: key topics, decisions made, and any open items.
3. Do not modify the log during a recap.

**Output contract:** A concise summary of the recorded history with explicit open items.

---

## Adding a new skill

Append a new `## Skill: <name>` section using the same structure: **Purpose**, **Trigger**, **Steps**, **Output contract**, and add a row to the **Skill index** table.
