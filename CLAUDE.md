# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A Markdown-only reference for writing `/goal` commands and autonomous loops in Claude Code, companion to the article *Stop Prompting Claude Code. Write the Loop That Prompts It.* There is no code, build, lint, or test tooling. The `npm run lint && npm test && npm run build` commands that appear throughout are illustrative gates for a hypothetical target project, not commands for this repo.

## How the documents fit together

Everything hangs off the **five-section goal**, written as XML tags inside `<goal>`: `<objective>`, `<why>`, `<done_when>` (with a nested `<evidence>`), `<out_of_scope>`, `<if_it_fails>`. The README's "Why XML tags" section explains the choice.

- `README.md` is the single source of truth for the five sections and their rules. Other files apply the rules; they do not restate them.
- `writing-done-when.md` goes deeper on `<done_when>` only: it adapts Anthropic's success-criteria and eval guidance (specific/measurable/achievable/relevant, choosing a grader, multiple dimensions, edge cases).
- `templates/loop-goal.md` is the blank skeleton. Its tag names must match the README exactly.
- `examples/` holds filled goals (dev feature, prod deploy).
- The template and examples are `.md` files with the prompt inside an `xml` code fence, because GitHub hides raw tags when rendering Markdown. Users copy the raw block into `.claude/loop-goal.md`. Placeholders use `[...]`, never angle brackets.
- `linear-card-template.md` stays in Markdown headings (Linear hides raw tags); its "How the loop consumes it" table maps each card section to a tag in `TASK.md`. It maps a Linear card onto the goal: the card supplies the per-item parts (`<objective>`, `<why>`, `<done_when>`, item scope); the standing `loop-goal.md` supplies the global parts (default out-of-scope, the gate, handoff, stop condition).
- `running-in-claude-code.md` covers execution: the three loop shapes (`/goal`, Stop hook, headless `claude -p`) and the mapping from loop concerns to CLI flags and hooks. The README's "How to run it" is its short version.

## Consistency invariants

When editing one file, check the others for these shared threads:

- **The running example** is the same everywhere: per-user rate limit on POST /api/upload, 100 requests per hour, HTTP 429 on the 101st, PR #123. Keep the numbers identical across README, examples, and the Linear card.
- **The gate command** is `npm run lint && npm test && npm run build` in every file that names one.
- **Every goal** (template, examples, filled card) carries the "never edit, weaken, skip, or delete a test or the gate" line and a `STOP CONDITION` bound in turns, time, or cost.
- **`<done_when>` lines** are observations, one fact per line, no "or", ordered weakest to strongest. New examples must obey the rules they teach.
- Claims about Claude Code behavior (flags, hook JSON, the `/goal` judge being a small lenient model that reads only the transcript) should match current Claude Code docs; verify before changing them.

## Style

Plain, direct prose with short sentences. Use commas, colons, or parentheses; the repo contains no em or en dashes. Commit messages: imperative subject line, then a one-paragraph body describing what the addition gives the reader.
