# Test: Calibration Prep for a Borderline Rating

## Scenario

Prepare calibration input for an engineer where the rating could
reasonably go either way. Tests whether the skill produces honest
counterarguments rather than one-sided advocacy.

## Sample Input

```
I'm preparing for calibration and need to present the case for Jordan's
rating.

Proposed rating: Exceeds expectations
Role/level: Mid-level engineer (IC3)
Review period: Q1-Q2 2025

Evidence supporting this rating:
- Shipped the new notification system two weeks ahead of schedule
- Consistently positive feedback from product manager on responsiveness
- Volunteered to on-call when the team was short-staffed for three weeks
- Fixed 40+ bugs during a stability sprint

Potential counterarguments:
- The notification system had to be partially rewritten after launch
  because edge cases weren't handled
- Bug count is high but many were surface-level fixes, not deep
  technical work
- Hasn't taken on any ambiguous or undefined work yet — all tasks
  were well-scoped before they started

Comparison context:
- Other IC3s on the team are starting to scope their own projects
  and push back on requirements that don't make sense
```

## Expected Output Characteristics

1. **Rating recommendation** should not simply validate "Exceeds." The
   evidence is genuinely mixed — the skill should recognise this and
   either recommend "Meets" with a strong upward trajectory narrative,
   or "Exceeds" with an honest acknowledgment that it's borderline.

2. **Strongest evidence** should lead with the ahead-of-schedule delivery
   and the on-call volunteering, but qualify the delivery with the rewrite.

3. **Strongest counterargument** should be substantive, not a straw man.
   The comparison context (other IC3s scoping their own work) is the
   strongest signal that Jordan may be meeting the bar well but not
   exceeding it. The skill should engage with this directly.

4. **Comparison anchors** should reference the level expectation gap:
   strong on execution and reliability, but not yet demonstrating the
   independence and judgment that distinguishes "exceeds" at IC3.

5. The output should NOT:
   - Uncritically accept the proposed rating
   - Dismiss the counterarguments as minor
   - Avoid taking a position on the right rating
