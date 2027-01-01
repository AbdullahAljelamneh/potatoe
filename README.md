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
cp -r potatoe/skills/potatoe potatoe/skills/senior-potato potatoe/skills/teach-me ~/.claude/skills/
```

## Use

```
/potatoe add pagination to the users list
/teach-me sliding window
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
Potato task: you get one small piece to code, the rest carries on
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
- **You learn from it:** you code one small piece yourself, and explain the whole change before it is committed.
- **A fresh context at 45%:** it writes a handoff file and passes the rest to a new agent, or asks you to type `/clear`.
- **One report** at the end, opened for you, instead of details scattered through the chat.

## The final report

When the work is done, and whenever you ask to commit, you get one local HTML page with:

- a plain-words summary and a short technical one
- architecture and data-flow diagrams with every arrow labelled
- a ready-to-send message for the front end, if something changed for them
- the decisions left for you
- what the tests cover and their results, and the PR descriptions

An example report, for an invented feature:

![Example final report](docs/report-example.png)

## Potato task: code a small piece yourself

At the start, `/potatoe` gives you one small, real piece of the plan, like a teammate would. You get a snippet with a gap, never a blank page.

1. **It starts easy:** the first one can be as simple as turning a string into an integer. Each task you get right makes the next one a step harder.
2. **Nobody waits:** the other work carries on as if your piece already works.
3. **Say "done" and it gets reviewed**, including your comments on how you thought about it. If it's wrong, you get one hint and one more try.
   Still wrong? It gets fixed and explained, and the next task is easier.

Type `skip` and a worker writes it instead.

## Senior potato: learn from every change

`senior-potato` is a coach that builds engineering intuition by making you explain a change instead of only reading about it.
`/potatoe` runs it before every commit; type `skip` to bypass it. You can also run it on its own with `/senior-potato`.

1. **Reading map:** the changed files in reading order, each with a "look for" task. No explanations yet; you read the code.
2. **3 to 4 quick questions** from a senior engineer, in 5 levels (find it, how it flows, why this way, what breaks or costs, defend it).
3. **One try per question.** A strong answer raises the level of the next question. A weak one ("I don't know", off-topic, very vague)
   gets the correct answer straight away, and the next question is easier.
4. **Close:** one reusable takeaway, and a private progress log on your machine. The next session starts one level lower, since people forget.

It never commits or pushes. Don't want it? Leave it out when you install, and `/potatoe` skips that step.

## Teach me: turn a confusing topic into a page you keep

`teach-me` is for the things you keep re-Googling and still don't quite get (sliding window, clustering, whatever). `/teach-me <topic>` writes you a short lesson page - no server, no API key, no extra cost beyond the conversation, since Claude writes the explanations and quiz itself.

1. **Three levels, one page:** ELI5 -> how it actually works -> where it bites. Each level is short on purpose.
2. **A small diagram per level** - whatever actually shows the idea (a sliding array window, points snapping into clusters), not decoration.
3. **One question per level.** Answer it right in the page to unlock the next level; answer wrong and it just shows you why, no penalty.
4. **One further-watching video**, if a good one exists - a real, searched-for explainer, never a guessed link.
5. **A local dashboard:** every topic you've run lives in `~/.claude/teach-me/index.html`, most recent first, so you can see what you've covered without digging through chat history.

Everything lives at `~/.claude/teach-me/` on your machine - nothing is hosted or pushed anywhere. The one exception is the video thumbnail/link, which only talks to YouTube if you open it. Two seeded examples (`sliding-window`, `clustering`) are in [`skills/teach-me/examples/`](skills/teach-me/examples/index.html) - download that folder and open `index.html` to try it before running it yourself.

## License

[MIT](LICENSE)
