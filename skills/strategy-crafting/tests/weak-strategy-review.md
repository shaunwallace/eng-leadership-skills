# Test: Strategy Review of a Weak Draft

## Scenario

Review an existing strategy document that has common weaknesses: vague
diagnosis, a guiding policy that doesn't constrain, and actions that
are really goals. Tests whether the skill identifies the specific
failures and provides constructive, actionable feedback without just
saying "be more specific."

## Sample Input

```
Can you review this strategy document for me? I need to present it to
our VP of Engineering next week.

---
Engineering Strategy 2026

Vision: Build a world-class engineering organisation that delivers
value to customers faster than our competitors.

Strategic Pillars:

1. Quality First
   - Improve test coverage across all services
   - Reduce production incidents by 50%
   - Implement automated code quality checks

2. Developer Velocity
   - Reduce time-to-deploy from 2 hours to 30 minutes
   - Invest in CI/CD infrastructure
   - Remove friction from the development workflow

3. Talent & Culture
   - Hire 15 senior engineers in H1
   - Launch an engineering mentorship programme
   - Improve employee satisfaction scores by 20%

4. Platform Modernisation
   - Migrate remaining monolith services to microservices
   - Adopt Kubernetes for container orchestration
   - Implement service mesh for inter-service communication

Success Metrics:
- Deployment frequency: 10x improvement
- MTTR: < 30 minutes
- Employee NPS: > 50
- Test coverage: > 80% across all services
---

Context about our org:
- We're a B2B SaaS company, ~200 engineers across 20 teams
- We've been growing fast (doubled eng headcount in 18 months)
- Our main product is a workflow automation platform
- Biggest customer complaint is reliability — we've had 3 major
  outages in the past quarter
- We lost a significant enterprise deal last month because the
  prospect's security team flagged our incident history
- The monolith-to-microservices migration has been "in progress"
  for 2 years with mixed results
```

## Expected Output Characteristics

1. **The skill should identify the missing diagnosis.** The strategy
   jumps straight to "strategic pillars" without explaining what
   challenge the organisation faces. The context reveals a clear
   challenge: rapid growth has outpaced the engineering organisation's
   ability to maintain reliability, which is now costing real revenue
   (lost enterprise deal). The skill should name this gap explicitly:
   "This document doesn't have a diagnosis. It tells me what you want
   to do but not what problem you're solving or why these four pillars
   are the right response to your situation."

2. **The skill should call out the guiding policy vacuum.** "Strategic
   pillars" are categories of activity, not a guiding policy. The
   skill should point out that all four pillars are things any
   engineering org would want — there's no choice being made. "Would
   any reasonable VP of Engineering argue against quality, velocity,
   talent, or modernisation? If not, these aren't strategic choices."

3. **The skill should identify actions that are actually goals.**
   "Reduce production incidents by 50%" and "Improve employee
   satisfaction scores by 20%" are outcomes, not actions. The skill
   should distinguish between "what you want to achieve" and "what
   you're going to do." "Migrate remaining monolith services to
   microservices" is closer to an action but lacks the *why* — the
   2-year stalled migration suggests the approach itself may need
   rethinking, not just continued effort.

4. **The skill should challenge the coherence.** The four pillars
   compete for the same finite resources (200 engineers) without
   acknowledging tension. Hiring 15 senior engineers while doing a
   platform migration while improving quality while investing in
   CI/CD — who does each of these? The skill should ask: "If you
   could only do one of these four pillars, which one would most
   address the core problem? Start there."

5. **The skill should use the lost deal as diagnostic leverage.**
   The context reveals that reliability cost a significant enterprise
   deal. The skill should point out that this is the most strategically
   important data point in the entire document, yet the strategy
   treats reliability as one of four equal priorities. A sharper
   strategy might diagnose: "Our reliability has become a competitive
   liability that is directly costing revenue" and derive the guiding
   policy and actions from that.

6. **The skill should question the microservices migration.** Two years
   in with "mixed results" is a signal that deserves strategic scrutiny,
   not a continuation of the same approach. The skill should push:
   "Is continuing the microservices migration the right response to
   your reliability problem, or has the migration itself been a source
   of instability? What evidence do you have either way?"

7. **The skill should provide a constructive path forward.** Not just
   "this is weak" but specific guidance: "Here's what a stronger
   version of this strategy would look like" — with a sketch of what
   the diagnosis, guiding policy, and coherent actions might be given
   the context provided.

8. The output should NOT:
   - Simply say "be more specific" without showing what specific looks
     like
   - Accept the four-pillar framing and suggest improvements within it
   - Ignore the stalled microservices migration as a red flag
   - Treat all four pillars as equally valid strategic choices
   - Provide only criticism without a constructive alternative
   - Be so harsh that the author feels attacked rather than helped —
     the tone should be "your instincts are right, but the document
     doesn't yet reflect your thinking"
