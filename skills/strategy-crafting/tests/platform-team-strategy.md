# Test: Platform Team Technical Strategy

## Scenario

Craft a strategy for a platform engineering team facing competing
demands and a reliability problem. Tests whether the skill produces a
strategy with a real diagnosis, a guiding policy that makes a hard
choice, and coherent actions — and whether it pushes back on the
author's framing to sharpen the thinking.

## Sample Input

```
I need to write a strategy for my platform engineering team for the
next year. Here's where we are:

Our team (8 engineers) owns the internal developer platform — CI/CD
pipelines, service templates, observability stack, and the internal
cloud abstraction layer. We serve about 120 engineers across 14
product teams.

Problems we're facing:
- Our CI/CD pipelines are slow. Average build time is 22 minutes,
  up from 8 minutes a year ago. Engineers are complaining loudly.
- Reliability of the platform itself is poor. We've had 6 incidents
  in the last quarter where a platform issue blocked deploys for
  multiple teams, totalling about 40 hours of lost engineering time.
- Product teams keep asking us to build custom integrations for their
  specific tools (3 open requests right now). If we say no, they
  build their own thing and then come to us when it breaks.
- We have significant tech debt in our cloud abstraction layer —
  it was built 3 years ago for a much smaller org and is creaking.
- Two of our most experienced engineers are likely to leave in the
  next 6 months (they've told me they're exploring options).
- Leadership wants us to support a new multi-region deployment
  capability for a key enterprise customer by Q3.

My instinct is that we need to invest in reliability and pay down
the tech debt, but I'm not sure how to prioritise all of this.
```

## Expected Output Characteristics

1. **The skill should challenge the framing before drafting.** The
   author has listed six problems. The skill should push back: "These
   are six different problems. A strategy needs to identify the *core*
   challenge. Which of these is the binding constraint — the one that,
   if solved, would make the others more tractable?" It should help
   the author see that some of these are symptoms (slow builds,
   reliability incidents) and some are causes (tech debt, team capacity).

2. **The diagnosis should be specific.** Not "we have too much to do"
   but something like: "The platform was built for a 40-engineer org
   and is now serving 120 engineers with the same architecture and a
   team that hasn't scaled proportionally. The binding constraint is
   that the cloud abstraction layer's design forces the team into
   reactive maintenance, consuming capacity that should go toward
   making the platform self-service and reliable at current scale.
   The retention risk compounds this — if the two senior engineers
   leave, the team loses the institutional knowledge needed to
   modernise the abstraction layer."

3. **The guiding policy should make a hard choice.** Something like:
   "For the next two quarters, we will prioritise platform reliability
   and the cloud abstraction layer rebuild over new capabilities. This
   means we will not build custom integrations, we will defer
   multi-region support, and we will say no to requests that don't
   reduce maintenance burden." The skill should surface that this
   means pushing back on leadership's Q3 multi-region ask — and help
   the author articulate why that trade-off is the right call.

4. **Actions should be coherent.** They should reinforce each other —
   e.g., addressing tech debt reduces incident load, which frees
   capacity, which makes retention easier (engineers don't leave teams
   that are drowning in toil). The actions should not be a grab bag
   of "fix CI + fix reliability + rebuild abstraction layer + do
   multi-region + retain engineers."

5. **Trade-offs should be explicit.** The strategy should clearly state
   what it's choosing not to do: custom integrations are deferred,
   multi-region is deferred or descoped, product team requests that
   don't align with reliability/rebuild work will be declined. Each
   trade-off should explain *why* — not because these things don't
   matter, but because the diagnosis points to a different priority.

6. **Measurement should be specific and include leading indicators.**
   Not just "improve reliability" but: "Reduce platform-caused deploy
   blockages from 6/quarter to ≤1/quarter within two quarters. Reduce
   average CI build time from 22 minutes to under 12 minutes within
   3 months. Leading indicator: percentage of team capacity spent on
   reactive maintenance (currently ~60%, target <30% by end of Q2)."

7. **Retention should be addressed strategically, not tactically.**
   The skill should recognise that "keep these two engineers" is not
   a strategy — it's a goal. The strategic response is to make the
   work compelling (modernisation is more interesting than maintenance)
   and to reduce the conditions causing burnout (constant firefighting).
   If the guiding policy shifts the team from reactive to proactive
   work, retention becomes a downstream effect, not a separate workstream.

8. The output should NOT:
   - List all six problems as equal priorities
   - Propose a strategy that tries to do everything
   - Avoid the hard conversation about deferring multi-region
   - Use vague language ("invest in quality", "improve developer
     experience") without specifics
   - Treat the symptoms (slow CI, incidents) as the diagnosis rather
     than tracing to underlying causes
   - Produce metrics that are purely lagging indicators
