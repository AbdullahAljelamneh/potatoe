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
- **One report, opened for you:** at the end and whenever you ask to commit: a plain-words summary, a short technical one, PR Lens diagrams with labelled arrows, a ready-to-send message for the front end, the test summary and the PR descriptions, all on one page.

## The final report

When the work is done, the skill gives you one page like this (example with an invented feature): a plain-words summary, a short technical one, architecture and data-flow diagrams from [PR Lens](https://github.com/coldteadotai/pr-lens) with every arrow labelled, a ready-to-send message for the front end, and the decisions left for you.

![Example final report](docs/report-example.png)

## Install

```sh
git clone https://github.com/AbdullahAljelamneh/potatoe
mkdir -p ~/.claude/skills
cp -r potatoe/skills/potatoe ~/.claude/skills/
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
