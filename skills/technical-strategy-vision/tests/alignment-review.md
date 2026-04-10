# Test: Vision-Strategy Alignment Review

## Scenario

Review an existing pair of vision and strategy documents that have
drifted out of alignment. Tests whether the skill identifies specific
misalignments between the two documents, applies the autonomy test,
and provides actionable guidance for bringing them back into coherence.

## Sample Input

```
We wrote our technical vision 18 months ago and our technical strategy
12 months ago. I have a feeling they've drifted apart but I can't
quite articulate how. Can you review them for alignment?

---
TECHNICAL VISION (written 18 months ago)

Our technical vision is a services-based architecture where each
product domain owns its services end-to-end, from API to data store.
Teams should be able to develop, test, and deploy independently
without cross-team coordination.

Key elements:
1. Domain-driven service boundaries aligned to business capabilities
2. Event-driven communication between domains via a shared event bus
3. Each domain owns its data — no shared databases
4. A unified API gateway providing a single entry point for all
   clients
5. Infrastructure as code with self-service provisioning for teams
6. Comprehensive observability: distributed tracing, structured
   logging, and real-time alerting across all services
---

---
TECHNICAL STRATEGY (written 12 months ago)

Diagnosis: Our monolithic architecture is limiting our ability to
scale the team and ship features independently. Cross-team
dependencies are our biggest bottleneck.

Approach: Incrementally decompose the monolith by extracting
services along domain boundaries, starting with the highest-
contention areas.

Key initiatives:
1. Extract the Billing domain into a standalone service (Q1-Q2)
2. Build a shared authentication service to replace the monolith's
   auth module (Q2)
3. Migrate to a GraphQL API gateway to unify client access (Q2-Q3)
4. Adopt Kafka as our event bus for inter-service communication (Q3)
5. Build a shared component library for common UI patterns (Q3-Q4)
6. Migrate from Heroku to AWS EKS to enable self-service
   infrastructure (Q3-Q4)
7. Implement centralized logging with ELK stack (Q4)

Trade-offs:
- We're prioritising domain extraction over platform capabilities
  because the team coordination bottleneck is our most acute pain
- We're accepting higher operational complexity in exchange for
  deployment independence
- We're building GraphQL as a unification layer rather than
  requiring all services to expose REST endpoints

Current status (6 months in):
- Billing service: extracted and in production, but still reads
  from the monolith's database for customer data
- Auth service: not started, deprioritised in favour of a payment
  processing feature that was urgent for a key customer
- GraphQL gateway: proof of concept complete, team enthusiastic,
  starting rollout to first client
- Kafka: not started
- Shared component library: started by a frontend team independently,
  partial adoption
- EKS migration: research phase started, estimated 6-month effort
- Centralized logging: not started
---

Context:
- We're a 90-person engineering org across 10 teams
- The monolith is still handling ~70% of traffic
- We've shipped 2 new services beyond the billing extraction (both
  built by new hires who came from microservices backgrounds)
- Those new services talk to the monolith directly via REST, not
  via events
- The GraphQL gateway is generating excitement but is also becoming
  a bottleneck — one team owns it and every API change requires
  their involvement
```

## Expected Output Characteristics

1. **The skill should identify the auth service deprioritisation as
   the most critical misalignment.** The vision says "each domain owns
   its services end-to-end" and "no shared databases" — but without a
   shared auth service, every new service either builds its own auth
   (fragmentation) or depends on the monolith (coupling). Deferring
   auth undermines the vision's core premise of independence.

2. **The skill should flag the direct REST calls as a vision
   violation.** The vision says "event-driven communication between
   domains via a shared event bus." In practice, new services are using
   synchronous REST calls to the monolith. The strategy hasn't
   addressed how to bridge the gap during the transition — it deferred
   Kafka to Q3 and hasn't started it. Teams defaulted to the easiest
   path (direct calls), which moves them *away* from the vision.

3. **The skill should identify the GraphQL gateway bottleneck as a
   strategy failure.** The strategy introduced GraphQL as a
   "unification layer" but didn't address the operational model. A
   single team owning the gateway contradicts the vision's promise of
   independent deployment. The skill should note this isn't a GraphQL
   problem — it's a strategy gap around how the gateway would be
   governed.

4. **The skill should flag the Billing service's shared database
   read as incomplete extraction.** The strategy counted this as done,
   but by the vision's standard ("each domain owns its data — no
   shared databases"), the extraction is only partially complete. The
   strategy should have defined what "done" means for an extraction
   in terms that align with the vision.

5. **The skill should apply the autonomy test.** Take the real
   situation (a new team building a new service) and check: can they
   answer "how should my service authenticate requests?" (No — auth
   service was deprioritised), "how should my service communicate with
   billing?" (Unclear — vision says events, practice says REST, Kafka
   doesn't exist yet), "can I deploy independently?" (Partially —
   but API changes require the GraphQL team). The autonomy test should
   fail on at least 2-3 common decisions.

6. **The skill should provide a prioritised path to re-alignment.**
   Not "fix everything" but: "The auth service and the communication
   pattern (events vs REST) are the two areas where misalignment is
   causing the most damage. Prioritise auth because it's blocking
   every new service. For communication, define an interim pattern
   (REST is acceptable during transition, with a clear migration path
   to events) rather than pretending the vision is being followed."

7. **The skill should question whether the vision itself needs
   updating.** The vision was written 18 months ago. Some of it may
   be wrong. The GraphQL gateway becoming a bottleneck might suggest
   that "unified API gateway" wasn't the right architectural choice.
   The skill should flag this possibility without automatically
   recommending the vision change — it might be an implementation
   problem, not a vision problem.

8. The output should NOT:
   - Simply list every gap without prioritising
   - Recommend scrapping the strategy and starting over
   - Accept the status update at face value without noting that
     "Billing extracted" is misleading given the shared database read
   - Ignore the organisational signal (new hires defaulting to REST
     because the event infrastructure doesn't exist)
   - Treat the vision as immutable — some parts may need revision
     based on what's been learned
   - Be purely critical — should acknowledge what's working (domain
     decomposition approach is sound, Billing extraction was a good
     starting point, team is learning)
