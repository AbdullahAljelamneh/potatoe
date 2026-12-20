---
name: potatoe
description: Plan-and-delegate workflow. The parent plans, specs and reviews; Sonnet subagents (high effort) and Codex implement small chunks. Use when the user types /potatoe or says "potatoe" with a task.
argument-hint: "<task, ticket or plan to carry out>"
---

Carry out this task the "potatoe" way: $ARGUMENTS

1. **Parent = planner + reviewer.** The main session (the higher model, at high effort) does not write the production code itself.
   It reads the plan and the real code, writes a detailed spec for each small chunk (files, signatures, behaviour, error cases,
   tests, project rules), consults the advisor before starting and before declaring done, and reviews every diff.
2. **Workers = implementers.** The parent sends each chunk to a **Sonnet subagent at high effort** with those details. The worker
   implements only that chunk, runs only the tests it added or touched, never runs git index commands (add, commit, stash,
   checkout, restore, reset, switch), and reports back. Keep one worker alive across chunks (follow-up messages) when the work
   is sequential; use parallel workers when chunks touch different files and do not depend on each other.
   **Codex too, by default: use Codex CLI as an extra worker alongside the Sonnet subagents to finish faster. Do not wait for the
   user to say "codex"; give Codex its own chunks (edit-only, the parent runs its tests) and review its diffs like any other worker's.**
3. **Small chunks, reviewed before moving on.** The parent reads each chunk's diff and fixes or sends back problems before the next
   chunk starts. Goal: high-quality code the first time, no circling back to fix later.
   **Comments:** put this rule in every worker spec (Codex too) and check it when reviewing diffs: Don't comment what the code already says. Add a short comment only for a reason, limit or trap the code can't show. Match the style of the surrounding file.
4. **Save time on testing.** Do NOT run the full suite after every small chunk. Every couple of chunks, run the targeted tests
   (new/changed tests + type/lint/format checks on touched files), in the background while the next chunk is being implemented.
   Only at the very end run every check (full test suites + all repo gates), then consult the advisor.
5. **Explain in plain words:** what each chunk did, what was tested, anything skipped or failing.
6. **Commits and pushes:** tell the user the files and a very short message first and wait for their OK. Never add a Co-Authored-By
   Claude line or "Generated with Claude Code" text. Run the project's build check before any push or PR.
