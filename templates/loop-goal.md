# Loop goal template

Copy the block below into `.claude/loop-goal.md` in your project and fill every `[...]`. Write the criteria in `<done_when>` with [`writing-done-when.md`](../writing-done-when.md).

```xml
<goal>
<objective>
[name the feature or outcome; self-contained so it survives a context reset]
</objective>

<why>
[only if it changes the plan; otherwise delete this tag]
</why>

<done_when>
- [observation 1, weakest]
- [observation 2]
- [observation N, strongest, the one that actually proves the goal]
<evidence>
Run each check and show its output. A green, surfaced result is the proof, never a claim.
</evidence>
</done_when>

<out_of_scope>
- [forbid the worst reasonable misinterpretation of the objective]
- Never edit, weaken, skip, or delete a test or the gate to make it pass.
</out_of_scope>

<if_it_fails>
- [recovery action, for example: roll back, open a draft PR, or report and stop]
- STOP CONDITION: [a bound in turns, time, or cost]
</if_it_fails>
</goal>
```
