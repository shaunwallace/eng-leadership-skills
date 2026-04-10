# Test: Engineering-Wide Technical Vision and Strategy

## Scenario

Create a technical vision and strategy for a mid-size engineering
organisation that needs to transition from a monolithic architecture
to support a multi-product future. Tests whether the skill produces
distinct but unified vision and strategy documents, connects them to
business context, and addresses the transition — not just the end state.

## Sample Input

```
I'm the VP of Engineering at a B2B SaaS company. We have about 150
engineers across 18 teams. I need to define our technical vision and
strategy. Here's our situation:

Business context:
- We started as a single-product company (project management tool)
  and are expanding into a platform play — we're launching a second
  product (resource planning) in Q4, and a third (time tracking and
  billing) is planned for next year.
- Our biggest customers are asking for tighter integrations between
  these products — they want a unified experience, not three separate
  tools.
- We're targeting enterprise customers, which means SOC2 compliance,
  SSO, audit logging, and multi-tenancy isolation are table stakes.
- Revenue target: 2x in 18 months. Most growth expected from landing
  new enterprise logos and expanding within existing accounts via the
  multi-product offering.

Current technical state:
- The original product is a Rails monolith (7 years old, ~400k LOC).
  It works, but it's slow to change — a single deploy takes 45 minutes
  and requires coordination across 3 teams.
- We've started building the new products as separate services (Node.js
  and Go), but they share a PostgreSQL database with the monolith for
  user and account data. This is already causing pain.
- Authentication is baked into the monolith. The new services use a
  hacky JWT bridge that breaks regularly.
- We have no shared design system — each product looks different.
- Observability is inconsistent — the monolith has good logging but
  poor metrics. The new services have good metrics but poor logging.
  Distributed tracing doesn't exist.
- We have no platform team. Infrastructure is managed by a mix of
  the SRE team (4 people) and tribal knowledge.

Team context:
- Most of our senior engineers grew up with the monolith and are
  strong in Rails. Distributed systems experience is thin.
- We hired 40 engineers in the last year. Onboarding takes ~3 months
  before someone can ship independently.
- Engineering morale is mixed — the teams building new products are
  excited. The teams maintaining the monolith feel stuck.

What I'm struggling with:
- How to think about the monolith — do we strangle it, rewrite it,
  or keep investing in it?
- How to build a real platform layer (auth, data, observability)
  without creating a bottleneck team
- How to give teams autonomy while keeping the products unified
  for enterprise customers
- How to do all this while hitting the revenue target — we can't
  stop shipping features for a year
```

## Expected Output Characteristics

1. **The skill should produce two distinct documents** — a technical
   vision and a technical strategy — not a single combined document.
   The vision describes the destination; the strategy describes the
   approach to getting there.

2. **Business context should anchor everything.** The vision should
   derive from the multi-product platform play and enterprise customer
   requirements, not from technology preferences. The reader should be
   able to trace every element of the vision back to a business need.

3. **The vision should be concrete and falsifiable.** Not "a modern
   microservices architecture" but specific descriptions of what the
   technical landscape looks like: a shared identity and access
   management layer that all products use, a data architecture that
   separates product data from shared platform data, an observability
   stack that provides unified tracing across all services, deploy
   independence for product teams. An engineer should be able to look
   at these in 3 years and say whether they were achieved.

4. **The strategy should have a clear diagnosis.** The binding
   constraint is likely the shared database and monolithic auth —
   these create coupling that prevents the multi-product architecture
   from working. The diagnosis should name this, not just list all
   the problems.

5. **The strategy should address the monolith question directly.**
   Given the context (working product, revenue-generating, 7 years
   of investment, team expertise), a full rewrite is almost certainly
   wrong. The strategy should recommend a strangler fig approach or
   similar incremental migration, and explain *why* — connecting to
   the constraint of needing to keep shipping features.

6. **The strategy should sequence the work.** Identity/auth first
   (it's blocking everything), then data layer separation, then
   product-specific decoupling — or a similarly reasoned sequence.
   The sequencing should reflect dependencies, not wishful parallelism.

7. **Architecture principles should resolve real tensions.** Not
   "build for scalability" but specific trade-off resolutions:
   - "Product teams own their data stores; shared data is accessed
     through platform APIs, not direct database queries"
   - "We consolidate on fewer technologies rather than letting each
     team choose independently"
   - "We invest in platform capabilities when two or more products
     need the same thing; not before"

8. **The skill should address the morale signal.** The monolith teams
   feeling stuck is a strategic input — if the strategy doesn't give
   them a meaningful role in the transition, the best people will
   leave. The strategy should connect the monolith decomposition work
   to interesting technical challenges, not frame it as maintenance.

9. **Trade-offs should be explicit.** What they're choosing not to do
   (e.g., not rewriting the monolith, not adopting Kubernetes this
   year, not building a dedicated platform team immediately) and why.

10. **The autonomy test should pass.** After reading both documents,
    a team lead should be able to answer: "Should my new service
    connect directly to the users table, or should I use the identity
    API?" without asking the VP.

11. The output should NOT:
    - Produce a single document that mixes vision and strategy
    - Start with technology choices rather than business needs
    - Ignore the transition — describing only the end state without
      addressing how to get there while shipping features
    - Recommend a big-bang rewrite of the monolith
    - Propose a timeline that ignores the 18-month revenue target
    - Include architecture principles that are generic truisms
    - Ignore the team capability constraint (thin distributed systems
      experience)
