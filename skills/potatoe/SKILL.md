---
name: potatoe
description: Plan-and-delegate workflow. The parent plans, specs and reviews; Sonnet subagents (high effort) and Codex implement small chunks. Use when the user types /potatoe or says "potatoe" with a task.
argument-hint: "<task, ticket or plan to carry out>"
---

Carry out this task the "potatoe" way: $ARGUMENTS

1. **Parent = planner + reviewer.** The main session (the higher model, at high effort) does not write the production code itself.
   It reads the plan and the real code, writes a detailed spec for each small chunk (files, signatures, behaviour, error cases,
   tests, project rules), and reviews every diff. If an `advisor` tool is available, it consults it before starting and before
   declaring done; otherwise it skips that.
2. **Workers = implementers.** The parent sends each chunk to a **Sonnet subagent at high effort** with those details. The worker
   implements only that chunk, runs only the tests it added or touched, never runs git index commands (add, commit, stash,
   checkout, restore, reset, switch), and reports back. Keep one worker alive across chunks (follow-up messages) when the work
   is sequential; use parallel workers when chunks touch different files and do not depend on each other.
   **Codex too, by default: if Codex CLI is installed, use it as an extra worker alongside the Sonnet subagents to finish faster;
   otherwise use Sonnet subagents only. Do not wait for the user to say "codex"; give Codex its own chunks (edit-only, the parent runs its tests) and review its diffs like any other worker's.**
3. **Small chunks, reviewed before moving on.** The parent reads each chunk's diff and fixes or sends back problems before the next
   chunk starts. Goal: high-quality code the first time, no circling back to fix later.
   **Comments:** put this rule in every worker spec (Codex too) and check it when reviewing diffs: Don't comment what the code already says. Add a short comment only for a reason, limit or trap the code can't show. Match the style of the surrounding file.
4. **Save time on testing.** Do NOT run the full suite after every small chunk. Every couple of chunks, run the targeted tests
   (new/changed tests + type/lint/format checks on touched files), in the background while the next chunk is being implemented.
   Only at the very end run every check (full test suites + all repo gates), then consult the advisor if there is one.
5. **Explain in plain words:** what each chunk did, what was tested, anything skipped or failing.
6. **Senior potato gate:** before proposing any commit or push, run the `senior-potato` skill on the work (skip this step if it is not installed). The user reads the code from
   a reading map, explains it in their own words, and a simulated senior engineer asks a few questions that adapt to their level (one try each).
   Do not explain the "why" first; that would give the answer away. They can type "skip" to bypass it.
7. **Commits and pushes:** tell the user the files and a very short message first and wait for their OK. Never add a Co-Authored-By
   Claude line or "Generated with Claude Code" text. Run the project's build check before any push or PR.
8. **Final report: one page with everything.** When the work is done, **and every time the user asks to commit anything**, give one
   report (a local HTML file, not uploaded anywhere unless the user says so) and **open it yourself**; never wait to be asked
   where it is. Test summary and PR descriptions go inside this page, not in separate files.
   - **Two summaries:** one in plain words that a non-technical reader understands (the purpose), and one short technical summary (a few lines or bullets).
   - **Diagrams:** the architecture and the data flow, drawn with [PR Lens](https://github.com/coldteadotai/pr-lens) (`npx skills add coldteadotai/pr-lens`; render locally, do not push a canvas unless the user agrees). Label every arrow with what it does ("reads from", "writes to"), and explain the diagram in a few numbered steps.
   - **For the front end:** only if something changed for them (a new or changed API, a flag, a removed field). Write the exact message to send, two or three short lines: what is ready, the route, anything they must do. If nothing changed for them, say so in one line.
   - **Open decisions** for the user, each with a one-line recommendation.
   - **Tests:** every new test gets a one-line docstring saying what it checks. The report has a test section: what each test file checks, how it plays out, what it does not cover, and which tests ran with their result.
   - **PR descriptions:** the text to paste for each PR, when there are PRs.
