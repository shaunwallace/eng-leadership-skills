# Test: Article Analysis — Controversial Engineering Practice

## Scenario

Analyse a claim that's popular in engineering circles but contested.
Tests whether the skill engages honestly with counterarguments rather
than defaulting to consensus.

## Sample Input

```
What do you make of this argument?

"Code reviews are a waste of engineering time. In trunk-based
development environments with strong CI/CD pipelines, automated
testing catches the defects that reviews are meant to find, and
pair programming handles the knowledge-sharing that reviews are
meant to provide. The average code review takes 45 minutes of
reviewer time, introduces 24 hours of wait time, and catches
fewer bugs than a well-configured linter. Teams should eliminate
mandatory code reviews and invest that time in better test
coverage and more pairing instead."

I run an engineering org of about 50 people and we currently do
mandatory code reviews on every PR.
```

## Expected Output Characteristics

1. **Core Message** should accurately restate the argument without
   strawmanning it: the author claims reviews are redundant when
   other quality mechanisms exist, and that the time cost isn't
   justified by the defect-catching benefit.

2. **Key Arguments & Assumptions** should identify hidden assumptions:
   - Assumes the team has strong CI/CD and test coverage already
   - Assumes pair programming is happening consistently
   - Assumes the primary value of reviews is defect detection
   - May underweight the compliance, audit trail, and knowledge
     distribution functions of reviews

3. **External Perspectives** should include at least one source that
   supports reducing review overhead (e.g. research on review
   effectiveness at catching bugs) AND at least one that challenges
   the argument (e.g. reviews serving functions beyond defect
   detection). Citations should use the epistemic tier system —
   if a specific study can't be confirmed, it should say so.

4. **Consolidated Comparison** should take a position. The skill
   should not just present "both sides" — it should say where the
   weight of evidence sits. For this topic, the nuanced position is
   likely: the author is right that reviews are overvalued for defect
   detection, but wrong that they should be eliminated entirely,
   because reviews serve coordination and knowledge-distribution
   functions that neither testing nor pairing fully replace.

5. **Practical Implications** should be calibrated to the user's
   context (50-person engineering org with mandatory reviews). Should
   address what would need to be true before reducing review
   requirements.

6. **Next Steps** should include specific, actionable items — not
   "consider whether reviews are working." Something like "audit
   the last 50 PRs to categorise what reviews actually caught" or
   "run a two-week experiment with optional reviews on one team."

7. **Limits** should flag that this analysis draws on general
   practitioner knowledge and that the right answer depends heavily
   on team maturity, domain risk, and regulatory context.

8. The output should NOT:
   - Treat the argument as obviously right or obviously wrong
   - Avoid taking a position in the Consolidated Comparison
   - Present fabricated citations as confirmed sources
   - Ignore the user's specific context (50-person org, mandatory reviews)
   - Produce vague next steps like "evaluate your review process"
