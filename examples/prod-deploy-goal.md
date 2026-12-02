# Example: production deploy goal

```xml
<goal>
<objective>
Deploy the rate-limit change (PR #123: max 100 uploads per hour per user, HTTP 429 on
exceed) to production.
</objective>

<why>
Production still runs the previous release without the limit, and one client is saturating
the upload workers. The fix is merged to main and validated in the sandbox environment.
</why>

<done_when>
- the release pipeline completes green for the new stable tag
- every API and worker pod runs the new tag, Ready, with 0 restarts after 10 minutes
- a smoke request as a normal user returns 2xx
- the 101st smoke request in an hour from the same user returns 429
<evidence>
Show the pipeline run URL, the `kubectl get pods` output, and the smoke-test responses.
</evidence>
</done_when>

<out_of_scope>
- No changes to autoscaling, timeouts, or cost limits.
- Deploy only via the pipeline; no manual kubectl edits.
- Never edit or skip a test or the gate to make the deploy pass.
</out_of_scope>

<if_it_fails>
- If pods are not healthy within 10 minutes, redeploy the previous stable tag via the
  pipeline and report what blocked.
- STOP CONDITION: 30 minutes, then report status and stop.
</if_it_fails>
</goal>
```
