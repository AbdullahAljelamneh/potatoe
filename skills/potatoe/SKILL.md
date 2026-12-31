---
name: potatoe
description: Plan-and-delegate workflow. The parent plans, specs and reviews; Sonnet subagents (high effort) and Codex implement small chunks, and the user codes one small piece. Use when the user types /potatoe or says "potatoe" with a task.
argument-hint: "<task, ticket or plan to carry out>"
---

Carry out this task the "potatoe" way: $ARGUMENTS

1. **Parent = planner + reviewer.** The main session (the higher model, at high effort) does not write the production code itself.
   It reads the plan and the real code, writes a detailed spec for each small chunk (files, signatures, behaviour, error cases,
   the specific behaviour to test, project rules), and reviews every diff. If an `advisor` tool is available, it consults it before starting and before
   declaring done; otherwise it skips that.
2. **Potato task: the user codes one small real piece.** Once the plan is ready, take one small, low-risk piece out of it and give it to the user, like
   a teammate would. It is real code the change needs, not an exercise. Never pick security, data deletion or migrations.
   - **Snippet, not a blank page:** put a stub in the real file (name, inputs, what it returns, one example, a gap to fill) and tell the user the file and line.
     Ask them to add a comment or two on their thinking, and to say "done" when finished.
   - **Start as easy as possible, then one step at a time:** (1) fill one blank, even just turning a string into an integer; (2) write one or two lines;
     (3) fill a function body with a comment for each step; (4) write the function from its name and one line; (5) the same with an edge case.
     Read the last level from `~/.claude/potatoe/tasks.md`; no file means level 1.
   - **Carry on as if it works:** build everything else against the stub's name, inputs and output. Do not wait, and no worker may touch the stub.
   - **On "done", review it:** read the thinking first, then the code, then run its test. Right: say what was good in one line.
     Wrong: say what is off in the thinking, give one hint ("try this"), and let them try **once** more. Still wrong: fix it, show the fix with the reason in two or three lines, and move on.
   - **Next level:** right first time, one up; right after the hint, same; fixed by you, one down (never below 1). Log the date, task and next level in that file.
     If enough work is left, offer another task at the new level, one at a time.
   - "skip" means the parent has a worker write it, no questions asked. If it is still open when everything else is done, ask: finish it or skip? Before the
     commit, remove the thinking comments.
3. **Workers = implementers.** The parent sends each chunk to a **Sonnet subagent at high effort** with those details. The worker
   implements only that chunk, runs only the tests it added or touched, never runs git index commands (add, commit, stash,
   checkout, restore, reset, switch), and reports back. Keep one worker alive across chunks (follow-up messages) when the work
   is sequential; use parallel workers when chunks touch different files and do not depend on each other.
   **Codex too, by default: if Codex CLI is installed, use it as an extra worker alongside the Sonnet subagents to finish faster;
   otherwise use Sonnet subagents only. Do not wait for the user to say "codex"; give Codex its own chunks (edit-only, the parent runs its tests) and review its diffs like any other worker's.**
4. **Small chunks, reviewed before moving on.** The parent reads each chunk's diff and fixes or sends back problems before the next
   chunk starts. Goal: high-quality code the first time, no circling back to fix later.
   **Comments:** put this rule in every worker spec (Codex too) and check it when reviewing diffs: Don't comment what the code already says. Add a short comment only for a reason, limit or trap the code can't show. Match the style of the surrounding file.
5. **Save time on testing.** Do NOT run the full suite after every small chunk. Every couple of chunks, run the targeted tests
   (new/changed tests + type/lint/format checks on touched files), in the background while the next chunk is being implemented.
   Only at the very end run every check (full test suites + all repo gates), then consult the advisor if there is one.
   **Fewer, sharper tests:** the spec names the exact behaviour to test; default to 1-3 tests per changed function or endpoint, never
   one per branch or edge case unless the spec says so. No test that can't fail: no asserting a mock returns what it was told to
   return, no re-deriving the expected value from the same logic under test, no snapshot that only locks in current output. If an
   existing test already covers the behaviour, extend it instead of adding a new one. A chunk that is implementation-only (the spec
   doesn't ask for tests) gets none, and the worker says so in its report instead of adding some anyway.
6. **Explain in plain words:** what each chunk did, what was tested, anything skipped or failing.
7. **Senior potato gate:** before proposing any commit or push, run the `senior-potato` skill on the work (skip this step if it is not installed). The user reads the code from
   a reading map, explains it in their own words, and a simulated senior engineer asks a few questions that adapt to their level (one try each).
   Do not explain the "why" first; that would give the answer away. They can type "skip" to bypass it.
8. **Commits and pushes:** tell the user the files and a very short message first and wait for their OK. Never add a Co-Authored-By
   Claude line or "Generated with Claude Code" text. Run the project's build check before any push or PR.
9. **Final report: one page with everything.** When the work is done, **and every time the user asks to commit anything**, give one
   report (a local HTML file, not uploaded anywhere unless the user says so) and **open it yourself**; never wait to be asked
   where it is. Test summary and PR descriptions go inside this page, not in separate files.
   - **Two summaries:** one in plain words that a non-technical reader understands (the purpose), and one short technical summary (a few lines or bullets).
   - **Diagrams:** the architecture and the data flow, drawn with [PR Lens](https://github.com/coldteadotai/pr-lens) (`npx skills add coldteadotai/pr-lens`; render locally, do not push a canvas unless the user agrees). Label every arrow with what it does ("reads from", "writes to"), and explain the diagram in a few numbered steps.
   - **For the front end:** only if something changed for them (a new or changed API, a flag, a removed field). Write the exact message to send, two or three short lines: what is ready, the route, anything they must do. If nothing changed for them, say so in one line.
   - **Open decisions** for the user, each with a one-line recommendation.
   - **Tests:** every new test gets a one-line docstring saying what it checks. The report has a test section: what each test file checks, how it plays out, what it does not cover, and which tests ran with their result.
   - **PR descriptions:** the text to paste for each PR, when there are PRs.
10. **Fresh context at 45%.** After each chunk or big step, the parent estimates how much of its context window is used. At about 45% or more
    (or if it cannot tell and the session has been big), and before starting the next chunk:
    - Refresh the project's `HANDOFF.md` (the `zerg-it` steps if that skill is installed): the true state, the plan's remaining chunks, what
      workers are still doing, anything waiting on the user's OK. No secrets, and no commit because of this step.
    - Carry on without waiting: hand the remaining work to a **new agent** with a fresh context that starts from the handoff, keeps these
      rules, and reports back briefly. Approvals do not pass to it: commits, pushes, deploys and anything costing money still go to the user.
    - If no such agent can be started, or the user would rather have a clean chat, tell them to type `/clear`. Claude cannot run it itself.
