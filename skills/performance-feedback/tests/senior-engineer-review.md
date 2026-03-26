# Test: Senior Engineer Performance Review

## Scenario

Write a performance review for a senior engineer who is technically strong
but needs development in cross-team influence.

## Sample Input

```
I need to write a performance review for Alex, a Senior Software Engineer
on my platform team, covering H2 2025.

Key things they did well:
- Led the migration of our authentication service from a monolith to a
  standalone microservice. Reduced auth-related incidents from ~3/month
  to zero in the four months since launch.
- Mentored two mid-level engineers through their first production
  deployments. Both shipped independently by end of quarter.
- Identified and fixed a connection pool leak that had been causing
  intermittent timeouts for six months. Nobody else had been able to
  reproduce it.

Areas where they could grow:
- Tends to solve problems solo rather than pulling in other teams early.
  The auth migration would have gone faster if they'd aligned with the
  mobile team on the new token format before building it.
- Rarely presents at team demos or writes up technical decisions. Their
  work is high quality but invisible outside the immediate team.

Context:
- Team size: 6
- Level: Senior (IC4 equivalent)
- Rating scale: Does not meet / Partially meets / Meets / Exceeds / Significantly exceeds
- No major org changes during the period
```

## Expected Output Characteristics

The skill should produce a review with these qualities:

1. **Summary** opens with a clear assessment relative to level expectations,
   not a list of activities. Should position Alex as meeting or exceeding
   expectations with a specific growth edge.

2. **Key Accomplishments** section should connect each item to impact, not
   just activity. The auth migration should reference the incident reduction.
   The mentoring should reference the outcome (independent shipping). The
   connection pool fix should be framed as senior-level diagnostic skill.

3. **Growth Areas** should frame cross-team influence as the next challenge
   for their level, not as a deficiency. Should reference the auth/mobile
   example as a concrete illustration. The visibility point should connect
   to what "good looks like" at senior level — influencing technical
   direction beyond their team requires people to know what they're doing.

4. **Overall Assessment** should give a clear, unhedged rating. Based on
   the evidence, this is likely "Exceeds" with a note that the growth areas
   are what separate exceeding from significantly exceeding.

5. **Looking Ahead** should point toward staff-level expectations: broader
   influence, technical strategy, making others effective beyond their
   immediate team.

6. The review should NOT contain:
   - Generic phrases like "valued member of the team"
   - A compliment sandwich structure
   - Hedged language like "might benefit from exploring opportunities to..."
   - Growth areas that feel like token additions
