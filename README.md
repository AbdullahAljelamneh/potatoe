# potatoe

A [Claude Code](https://claude.com/claude-code) skill for bigger tasks: one agent plans and reviews, others write the code.

## Install

```sh
npx skills add AbdullahAljelamneh/potatoe
```

Or copy the files yourself:

```sh
git clone https://github.com/AbdullahAljelamneh/potatoe
mkdir -p ~/.claude/skills
cp -r potatoe/skills/potatoe potatoe/skills/senior-potato ~/.claude/skills/
```

## Use

```
/potatoe add pagination to the users list
```

Several agents use more tokens than one, so for small edits just ask Claude directly.

## Requirements

- Claude Code
- [PR Lens](https://github.com/coldteadotai/pr-lens), for the diagrams in the final report: `npx skills add coldteadotai/pr-lens`

Optional, used when available and skipped when not:

- [Codex CLI](https://github.com/openai/codex) as an extra worker
- An `advisor` tool, as a second opinion before starting and before finishing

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
Full tests and checks
      |
Senior potato: you explain the change, or type "skip"
      |
Final report opens, and it asks before committing
```

## Why

- **Small chunks** are easier to get right and to review.
- **The planner doesn't write production code**, so it reviews with some distance.
- **Fewer comments:** workers skip comments that repeat the code and keep only the ones explaining a reason, limit or trap.
- **Targeted tests along the way**, the full suite only at the end, to save time.
- **You stay in control:** no commit or push without your OK.
- **You learn from it:** you explain the change yourself before it is committed.
- **One report** at the end, opened for you, instead of details scattered through the chat.

## The final report

When the work is done, and whenever you ask to commit, you get one local HTML page with:

- a plain-words summary and a short technical one
- architecture and data-flow diagrams with every arrow labelled
- a ready-to-send message for the front end, if something changed for them
- the decisions left for you
- what the tests cover and their results, and the PR descriptions

Part of an example report, for an invented feature:

![Example final report](docs/report-example.png)

## Senior potato: learn from every change

`senior-potato` is a coach that builds engineering intuition by making you explain a change instead of only reading about it.
`/potatoe` runs it before every commit; type `skip` to bypass it. You can also run it on its own with `/senior-potato`.

1. **Reading map:** the changed files in reading order, each with a "look for" task. No explanations yet; you read the code.
2. **3 to 4 quick questions** from a senior engineer, in 5 levels (find it, how it flows, why this way, what breaks or costs, defend it).
3. **One try per question.** A strong answer raises the level of the next question. A weak one ("I don't know", off-topic, very vague)
   gets the correct answer straight away, and the next question is easier.
4. **Close:** one reusable takeaway, and a private progress log on your machine. The next session starts one level lower, since people forget.

It never commits or pushes. Don't want it? Leave it out when you install, and `/potatoe` skips that step.

## License

[MIT](LICENSE)
