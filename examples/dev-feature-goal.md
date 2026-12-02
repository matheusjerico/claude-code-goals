# Example: dev feature goal

```xml
<goal>
<objective>
Add per-user rate limiting to POST /api/upload: 100 requests per hour per user, returning
HTTP 429 when exceeded.
</objective>

<why>
The bug only shows up across real requests, so this needs the integration test against the
middleware, not a unit test.
</why>

<done_when>
- `npm run lint` exits 0
- `npm run build` exits 0
- `npm test` exits 0 with zero skipped tests
- a new integration test asserts that one user's first 100 requests in an hour succeed and
  the 101st returns 429
- a second new test asserts that two users do not share a bucket
- the change is committed with a descriptive message
<evidence>
Show the output of all three commands and the names of the two new tests. A green run,
surfaced in the transcript, is the proof. Do not claim done without it.
</evidence>
</done_when>

<out_of_scope>
- Do not change the auth middleware or the upload handler's business logic.
- Use the rate limiter already in package.json; add no new dependency.
- Never edit, weaken, skip, or delete a test to make the suite pass.
</out_of_scope>

<if_it_fails>
- If the integration test is not green within the budget, open a draft PR with what you have
  and a note on what is blocking. Do not force it.
- STOP CONDITION: 15 turns or $2, whichever comes first.
</if_it_fails>
</goal>
```
