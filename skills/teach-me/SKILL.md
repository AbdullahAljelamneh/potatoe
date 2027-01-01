---
name: teach-me
description: Turns one confusing topic into a short three-level lesson page (ELI5 -> practitioner -> deep dive, one quiz question per level) and keeps a local log of every topic covered. Use when the user types /teach-me or says "teach me <topic>".
argument-hint: "<the topic you find confusing, e.g. sliding window, clustering>"
---

Teach `$ARGUMENTS` the "teach-me" way: a short page, not a lecture, and nothing the user has to read twice.

No API calls, no external model, no tokens beyond this conversation: you write every explanation and every question yourself, right now, as plain HTML/CSS/JS. The page that comes out of this is fully self-contained and grades itself in the browser - it needs no server and no network to be opened later.

## Step 0: find the topic and the history

1. If `$ARGUMENTS` is empty, ask what they're stuck on. One topic per run.
2. Slugify the topic (lowercase, hyphens) for file names, e.g. `sliding window` -> `sliding-window`.
3. Read `~/.claude/teach-me/progress.json` if it exists (create `~/.claude/teach-me/` and `~/.claude/teach-me/lessons/` if missing; no file means this is the first topic ever).
4. If this exact topic (or an obvious near-match, e.g. "clustering" vs "k-means clustering") already has a lesson file, say so and ask: open it again, or redo it from scratch because it never clicked. Default to redoing it if they don't answer.

## Step 1: write the three levels

Keep the whole thing short - this is meant to take a few minutes, not replace a course. For each level, write:

- **Level 1 - ELI5.** Plain words, one concrete everyday analogy, no jargon, no code. ~100-150 words.
- **Level 2 - How it actually works.** The real mechanism, correct terminology, a minimal code snippet or worked example where that's the natural way to show it (e.g. a 5-line Python loop for sliding window, a 2D scatterplot description for clustering). ~150-250 words.
- **Level 3 - Where it bites.** Edge cases, complexity/trade-offs, when it's the wrong tool, the kind of follow-up question an interviewer would ask. ~150-250 words.

Never pad these to look thorough - cut anything that isn't doing work. If you can't explain a level in the word count above, the explanation is trying to do too much; narrow it.

For each level, write exactly **one** multiple-choice question (4 options, 1 correct) that checks the thing just explained, not trivia or wording from the text. Write a one-line explanation for why the right answer is right, shown after they answer either way.

For each level, also draw one small inline SVG diagram of the concept that level just explained (an array with a window highlighted and sliding, two pointers on a line, points colored into clusters, a centroid moving - whatever actually shows the idea for this topic). Flat shapes only, no gradients/shadows/emoji, same palette as the page (Step 2). Keep every on-diagram label short enough to fit the diagram's width - before finalizing, roughly check `len(label) * font_size * 0.6` against the available space either side of its anchor, and shorten the label (never shrink the font below ~11px) if it would overflow. A diagram that doesn't add anything beyond the text is skippable for that level - don't force one in.

Once, for the whole topic (not per level): if a web-search tool is available in this session, search for one well-regarded, on-topic explainer video (prefer an established channel on the exact concept) and note its real YouTube video ID, title and channel - never invent an ID or guess one from memory. If no search tool is available, or nothing good turns up, skip the video section entirely rather than fabricate one.

## Step 2: build the page

Write one self-contained HTML file (inline CSS + vanilla JS, no external requests, no frameworks, no build step) with:

- A short header: the topic, today's date.
- Level 1 open and visible. Levels 2 and 3 present in the DOM but visually locked/collapsed until the level before them is answered correctly.
- Each level: its explanation, its diagram (if any), then its question as radio buttons + a "Check" button. Checking runs client-side JS only - no network call, no grading by anyone else. Wrong answer: show the one-line explanation and let them pick again, no penalty, this is learning, not a test. Right answer: show the explanation, mark the level done, unlock the next one.
- After level 3 is passed: a small "mastered" banner with the date.
- If you found a video (Step 1), one "further watching" card below the mastered banner: a thumbnail (`https://img.youtube.com/vi/<id>/hqdefault.jpg`), the real title and channel, linking out to `https://www.youtube.com/watch?v=<id>` in a new tab. This is the only thing on the page that touches the network, and only if the user clicks it - say so in the footer.
- Styling: plain and easy to read - neutral background, one accent color, generous line-height, system font stack. Avoid the cliche AI-generated look (no purple/blue gradients, no glassmorphism, no emoji-as-icons). It should look like a clean personal tool, not a marketing page.

Save it to `~/.claude/teach-me/lessons/<slug>.html`.

## Step 3: update the log

1. Update `~/.claude/teach-me/progress.json`: an array of `{ topic, slug, first_done, last_done, levels_passed }`. Add a new entry, or update the existing one for a repeat/redo (keep `first_done`, bump `last_done` and `levels_passed`).
2. Regenerate `~/.claude/teach-me/index.html` from that JSON: a plain dashboard listing every topic, most recent first, each as a link to its `lessons/<slug>.html` file, with the date and how many of the 3 levels were passed last time. This is the one page they open to see everything they've covered - keep it as short and scannable as the lesson pages. Same styling rules as Step 2.
3. Both files are local only - never push, upload, or suggest hosting them anywhere. They live on this machine and move with it if the user copies `~/.claude/teach-me/` themselves.

## Step 4: hand it back

Tell the user, in one or two lines: the file path to the lesson (`~/.claude/teach-me/lessons/<slug>.html`) and that the dashboard at `~/.claude/teach-me/index.html` now includes it. Don't re-explain the topic in chat - the page is the deliverable.
