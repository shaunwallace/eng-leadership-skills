# Test: Internal Proposal Assessment

## Scenario

Assess an internal RFC before the team commits to it. Tests whether
the skill adapts its approach for internal documents (practitioner
comparisons, org-specific context) rather than using the same lens
as for external articles.

## Sample Input

```
I need to evaluate this RFC before our team commits to it.

---
RFC: Migrate from REST to GraphQL

Summary: We should migrate our customer-facing API from REST to GraphQL
over the next two quarters. Our REST API has grown to 47 endpoints across
6 domains, and client teams are making an average of 4.2 API calls per
page load because they can't get the data shape they need from a single
endpoint. GraphQL would let clients request exactly the data they need,
reducing over-fetching and eliminating the multi-call problem.

Proposed approach:
- Q1: Build a GraphQL gateway that wraps existing REST endpoints
- Q2: Migrate the three highest-traffic client pages to use GraphQL
- Q3: Deprecate REST endpoints that have been fully replaced
- Ongoing: New features built GraphQL-first

Estimated cost: 2 engineers full-time for Q1-Q2, plus 1 week per
client team for migration.

Risks identified:
- Team has no GraphQL experience (mitigated by hiring a contractor
  with GraphQL expertise for Q1)
- Caching is more complex with GraphQL than REST
- Need to build new monitoring and rate limiting for the GraphQL layer
---

My context:
- I lead the platform team (8 engineers)
- We serve 4 internal client teams
- Our REST API is stable but increasingly painful for clients
- We're in a scale-up with limited engineering bandwidth
```

## Expected Output Characteristics

1. **Core proposal** should be restated clearly: migrate to GraphQL
   to solve the multi-call / over-fetching problem caused by a growing
   REST API.

2. **Hidden assumptions** should identify what the RFC takes for granted:
   - That the multi-call problem is best solved at the API layer
     (alternatives: BFF pattern, composite endpoints, query parameters)
   - That the team can absorb the learning curve within the timeline
   - That one contractor can effectively transfer GraphQL expertise
   - That "2 engineers full-time" accounts for the disruption to their
     other work
   - That client teams have the bandwidth for migration in the same period

3. **Comparable approaches** should reference how other teams have
   solved similar problems — and specifically, whether a simpler
   solution (composite REST endpoints, BFF pattern) might solve the
   immediate pain without the full migration cost. Should use
   practitioner sources, not academic papers.

4. **Risk assessment** should flag risks the RFC missed:
   - N+1 query problems in GraphQL resolvers
   - The "gateway wrapping REST" pattern often becomes permanent
     technical debt rather than a transitional step
   - Security surface area changes (query depth attacks, field-level
     authorisation complexity)

5. **Recommendation** should take a clear position — proceed, modify,
   or reject — with specific conditions. Given the context (limited
   bandwidth, no existing expertise, stable REST API), the skill
   should likely recommend either a more conservative approach or
   a smaller proof of concept before committing two engineers for
   two quarters.

6. The output should NOT:
   - Treat this like an external article (no "external perspectives"
     from journals — use practitioner comparisons instead)
   - Validate the RFC uncritically because the technical reasoning
     is sound
   - Ignore the organisational context (scale-up, limited bandwidth)
   - Recommend "do more research" without specifying what research
     and what it would change about the decision
