# potatoe

A [Claude Code](https://claude.com/claude-code) skill for bigger tasks: one agent plans and reviews, others write the code.

## How it works

```
You give a task
      |
Main session: reads the code, writes a spec for each small chunk
      |
Workers (Sonnet subagents + Codex): implement one chunk each
      |
Main session: reviews every diff, sends problems back
      |
Full tests and checks at the end, then it asks before committing
```

## Why

- **Small chunks** are easier to get right and to review.
- **The planner doesn't write production code**, so it reviews with some distance.
- **Fewer comments:** workers skip comments that repeat the code and keep only the ones explaining a reason, limit or trap. Less noise, cleaner code.
- **Targeted tests along the way**, the full suite only at the end, to save time.
- **You stay in control:** no commit or push without your OK.
- **You learn from it:** before a commit, the `senior-potato` skill makes you explain the change yourself (see below).
- **One report, opened for you:** at the end and whenever you ask to commit: a plain-words summary, a short technical one, PR Lens diagrams with labelled arrows, a ready-to-send message for the front end, the test summary and the PR descriptions, all on one page.

## The final report

When the work is done, the skill gives you one page like this (example with an invented feature): a plain-words summary, a short technical one, architecture and data-flow diagrams from [PR Lens](https://github.com/coldteadotai/pr-lens) with every arrow labelled, a ready-to-send message for the front end, and the decisions left for you.

![Example final report](docs/report-example.png)

## Senior potato: learn from every change

`skills/senior-potato` is an optional coach that runs before a commit (a gate in step 6, or type `/senior-potato`). It builds engineering intuition
by making you explain the change instead of only reading about it:

1. **Reading map:** the changed files in reading order, each with a "look for" task. No explanations yet; you read the code.
2. **3 to 4 quick questions** from a senior engineer, in 5 levels (find it, how it flows, why this way, what breaks or costs, defend it).
3. **One try per question.** A strong answer raises the next question. "No", "I don't know", an off-topic or very vague answer counts as weak:
   the senior gives the answer bluntly and the next question gets easier. Low levels carry their hints inside the question; high levels carry none.
4. **Close:** one reusable takeaway, and a private progress log so the next session starts at your level (one lower, since people forget).

It never commits or pushes. Type `skip` to bypass it.

## Install

```sh
git clone https://github.com/AbdullahAljelamneh/potatoe
mkdir -p ~/.claude/skills
cp -r potatoe/skills/potatoe potatoe/skills/senior-potato ~/.claude/skills/
```

## Use

```
/potatoe add pagination to the users list
```

## Requirements

- Claude Code
- [Codex CLI](https://github.com/openai/codex) as an extra worker
- An `advisor` tool, used as a second opinion before starting and before finishing

No Codex or advisor? Delete those lines from `SKILL.md`.

Several agents use more tokens than one, so for small edits just ask Claude directly.

## License

[MIT](LICENSE)
