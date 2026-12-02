# Writing the `<done_when>` section

`<done_when>` holds the success criteria for the loop. Anthropic's guidance on [defining success criteria and building evals](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests) applies to it directly: each line is a small eval that the agent must pass before it is allowed to stop. This page adapts that guidance to coding and ops loops. The base rules (observations, one fact per line, no "or", weakest to strongest) are in the [README](README.md#3-done_when).

## 1. Make every line specific, measurable, achievable, and relevant

Anthropic's docs list four properties of good success criteria. Test each line against all four.

| Property | Meaning in a goal | Bad | Good |
|----------|-------------------|-----|------|
| **Specific** | Names the exact behavior, endpoint, file, or command | "rate limiting works" | "the 101st POST /api/upload from one user in an hour returns 429" |
| **Measurable** | Has a number, exit code, status, or a yes/no answer | "the endpoint is fast" | "p95 latency of POST /api/upload is under 200 ms over 1,000 requests" |
| **Achievable** | The target is reachable from today's baseline within the stop condition | "100% test coverage" on a legacy module at 20% | "coverage of `src/middleware/` does not drop below today's 78%" |
| **Relevant** | It proves the objective, not something nearby | "the README mentions rate limiting" | "two users do not share a rate-limit bucket" |

Fuzzy qualities can still be measured. Anthropic's example turns "safe outputs" into "less than 0.1% of outputs out of 10,000 trials flagged for toxicity." Do the same with "fast", "stable", and "no regressions":

- "no regressions" becomes "`npm test` exits 0 with zero skipped tests"
- "stable" becomes "every pod is Ready with 0 restarts after 10 minutes"
- "clean code" becomes "`npm run lint` exits 0 with zero warnings"

## 2. Choose a grader for each line, and prefer code

Anthropic's rule is to "choose the fastest, most reliable, most scalable method." Code-based grading is the fastest and most reliable. LLM-based grading is flexible but must be tested for reliability. Human grading is slow and expensive, so "avoid if possible." In a loop, each one maps to a mechanism:

| Grader | In a loop | Use it for | Write the line as |
|--------|-----------|------------|-------------------|
| **Code-graded** | A Stop hook, CI, or a command whose output the agent shows | Anything a script can check: exit codes, HTTP status, string match, counts, thresholds | An exact command plus its expected result |
| **LLM-graded** | The `/goal` judge, or a separate reviewer model | Qualities no script can check, such as whether an error message is clear or a log explains the failure | A yes/no question with one right answer |
| **Human-graded** | You, after the loop | Taste, product fit, anything with real risk | Not in `<done_when>`; send it to `<if_it_fails>` or a PR review |

Rules that follow from this:

- **Automate when possible.** If a line can be checked by code, make it code-checked and name the command. The `/goal` judge only reads the transcript, so put that command's output in `<evidence>`.
- **Make LLM-graded lines binary.** Anthropic's grader prompts end with "Output only 'yes' or 'no'." Write "the 429 response body names the limit and the reset time" rather than "the 429 message is user-friendly."
- **Give the judge a rubric.** Anthropic recommends "detailed, clear rubrics" that say what makes an answer fail automatically. If a line needs judgment, add the rubric in a nested `<rubric>` tag right under it.
- **Keep the doer and the checker separate.** Anthropic recommends grading with a different model from the one that produced the output. A Stop hook or CI is the strongest checker because the agent cannot talk it into passing.

## 3. Cover more than one dimension

Anthropic notes that "most use cases need multidimensional evaluation." A goal that only checks the happy path will stop as soon as the happy path works. Go through these dimensions and keep the ones your objective needs:

| Dimension | Question | Example line |
|-----------|----------|--------------|
| Task fidelity | Does the new behavior work? | "the 101st request in an hour returns 429" |
| Edge cases | Does it hold at the boundaries? | "the 100th request returns 2xx" |
| Consistency | Do equivalent inputs behave the same? | "two users do not share a bucket" |
| Regression | Does everything that worked before still work? | "`npm test` exits 0 with zero skipped tests" |
| Latency | Is it fast enough? | "p95 under 200 ms over 1,000 requests" |
| Cost | Does it stay within budget? | "no new dependency in package.json" |
| Privacy | Does it keep sensitive data out of places it should not be? | "no user ID or token appears in the 429 response or the logs" |

Cost and scope limits can also go in `<out_of_scope>`. Put a limit in `<done_when>` only when you want it checked and shown as evidence.

## 4. Write the edge cases in

Anthropic's evals include irrelevant or missing input, very long input, and ambiguous cases. For a code change, name the boundaries the agent would otherwise skip:

- the exact boundary and one step past it (100 succeeds, 101 fails)
- empty, missing, or malformed input (no auth header, a zero-byte upload)
- the window resetting (the first request after the hour returns 2xx)
- more than one actor (two users, two pods)

One clear line per edge case is better than a vague line that covers all of them.

## 5. Checklist for each line

- [ ] It describes an observation, not an activity.
- [ ] It is specific: it names the endpoint, command, or file.
- [ ] It is measurable: it has a number, an exit code, a status, or a yes/no answer.
- [ ] It is achievable from today's baseline within the stop condition.
- [ ] It is relevant: if it passes, the objective is closer to being proven.
- [ ] Its grader is known: code where possible, a binary LLM check otherwise.
- [ ] `<evidence>` asks for the output that proves it.

## Before and after

Before:

```xml
<done_when>
- rate limiting is implemented and tested
- performance is fine
</done_when>
```

After:

```xml
<done_when>
- `npm run lint` exits 0
- `npm test` exits 0 with zero skipped tests
- a new integration test asserts that one user's 100th request in an hour returns 2xx
- the same test asserts that the 101st returns 429
- a new test asserts that two users do not share a bucket
- p95 latency of POST /api/upload stays under 200 ms over 1,000 requests in the load script
<evidence>
Show the output of lint, test, and the load script, and the names of the new tests.
</evidence>
</done_when>
```
