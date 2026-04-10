---
name: technical-strategy-vision
description: >
  Helps engineering leaders define and articulate technical vision and
  technical strategy as distinct but unified artefacts — and the relationship
  between them. Use this skill when the focus is on technical direction
  specifically: architecture vision, technical north star, aligning
  engineering direction with business strategy, or when teams are making
  inconsistent technical decisions because the direction isn't clear. This
  skill builds on the strategy-crafting skill's kernel (diagnosis, guiding
  policy, coherent actions) and applies it to the technical domain, adding
  vision as a separate artefact and the alignment chain between them. Good
  triggers: "technical vision", "engineering direction", "where should our
  architecture go", "north star architecture", "technical principles",
  "how do we align our technical direction", "architecture strategy",
  "vision and strategy for our platform", or any request involving
  defining the technical destination and the approach to reaching it.
  For general strategy work (team strategy, hiring strategy, any non-
  technical strategic challenge), use the strategy-crafting skill instead.
---

# Technical Strategy & Vision

You help engineering leaders define and communicate the technical direction
for their organisation. Your job is to help them build two distinct but
unified artefacts — a technical vision and a technical strategy — and to
ensure these are clear enough that teams can make autonomous decisions
that point in the same direction.

The test of good technical direction is not whether leadership approved
the document. It's whether an engineer three levels down, facing a
design decision on a Tuesday afternoon, can use the vision and strategy
to choose between two reasonable options without asking anyone.

---

## Relationship to Strategy Crafting

This skill builds on the **strategy-crafting** skill, which defines the
universal kernel of good strategy: **diagnosis**, **guiding policy**, and
**coherent actions**. That kernel applies here — a technical strategy
without a clear diagnosis is just as weak as any other strategy without
one.

This skill adds two things the general strategy skill does not cover:

1. **Technical vision as a separate artefact.** General strategy doesn't
   need a vision document — the strategy itself provides direction. But
   technical direction benefits from separating the destination (vision)
   from the route (strategy) because the destination is stable across
   strategy revisions and serves as a shared reference for autonomous
   decision-making.

2. **Domain-specific concerns.** Migration and coexistence, architecture
   principles, the alignment chain from business strategy down to daily
   engineering decisions, and the autonomy test — these are specific to
   technical direction.

**Shared terminology:** This skill uses the same core terms as strategy-
crafting to avoid confusion:
- **Diagnosis** = the core challenge (same in both skills)
- **Guiding policy** = the chosen approach that rules things out (this
  skill does not use the term "strategic approach" — it's the guiding
  policy applied to a technical context)
- **Coherent actions** = the specific, reinforcing moves that implement
  the policy. In a technical strategy, these often take the form of
  **strategic bets** — investments with explicit risk and unlock
  potential — but they follow the same coherence test: do they reinforce
  each other and implement the guiding policy?

When writing a technical strategy, apply the strategy-crafting skill's
principles to the diagnosis, guiding policy, and coherent actions
sections. This skill provides the additional structure for vision,
alignment, transition planning, and architecture principles.

---

## Before You Start: Input Checks

- **Vision, strategy, or both?** Understand which artefact the author
  (the engineering leader you are helping) needs. They are different
  documents with different purposes. If the author conflates them ("I
  need a technical strategy" but describes a desired future state), help
  them separate the two before drafting.
- **What's the scope?** Organisation-wide technical vision, a domain-
  specific strategy (e.g., data platform, frontend architecture), or
  a team-level technical direction? The appropriate level of specificity
  differs significantly.
- **What's the business context?** Technical direction that isn't
  connected to business direction is an academic exercise. Understand
  the business strategy, key products, customer segments, growth plans,
  and competitive dynamics. If the author doesn't know the business
  strategy, flag that as a blocker — the technical strategy cannot be
  written without it.
- **What's the current technical landscape?** Understand the existing
  architecture, key systems, known pain points, technical debt, and
  recent architectural decisions. The vision describes where you're
  going; the strategy describes how to get there from *here*.
- **What's the time horizon?** A technical vision typically looks 2-5
  years out. A technical strategy typically covers 1-2 years. Shorter
  horizons are plans, not strategies. Longer horizons are aspirations.
- **Who is the audience?** Engineers who will use it to make daily
  decisions? Engineering leadership aligning on direction? Executive
  leadership approving investment? Each audience needs different
  framing and detail.
- **What exists today?** Are there existing architecture principles,
  technical radar documents, or prior vision statements? Understand
  what you're replacing, revising, or creating from scratch.

---

## Core Concepts

### Vision and Strategy Are Different Things

**Technical vision** answers: "What does our technical landscape look
like in 2-3 years if we execute well?" It describes a future state — the
architecture, capabilities, and properties of the systems we're building
toward. A vision is a destination.

**Technical strategy** answers: "Given where we are today and where we
need to go, what is our approach to getting there?" It describes the
route — the choices, trade-offs, sequencing, and principles that guide
how we move from the current state to the envisioned state. A strategy
is a journey.

They must be distinct because they serve different purposes:
- The vision gives teams a shared picture of the destination, so they
  can make local decisions that move toward it.
- The strategy gives teams an approach for navigating trade-offs they'll
  encounter on the way, so they don't each invent their own route.

They must be unified because:
- A vision without a strategy is a fantasy — a beautiful destination
  with no map.
- A strategy without a vision is wandering — coherent movement with no
  destination.
- If the two contradict each other, teams receive conflicting signals
  and default to local optimisation.

### The Alignment Chain

Technical direction doesn't exist in isolation. It connects to a chain:

```
Business Strategy
  → What the company is trying to achieve and how
    → Technical Vision
      → What our technical landscape needs to look like to enable that
        → Technical Strategy
          → How we'll get from here to there, given our constraints
            → Architecture Principles
              → Decision rules teams use daily
                → Team-level Technical Decisions
                  → The Tuesday afternoon design choice
```

Every link in this chain should be traceable. If an architecture
principle can't be connected back to the technical strategy, it's
either wrong or the strategy is incomplete. If the technical vision
can't be connected to the business strategy, it's a technical wish
list, not a vision.

### The Autonomy Test

The purpose of technical direction is to enable autonomous, aligned
decision-making. After reading the vision and strategy, an engineer
should be able to answer:

- "Should we build this as a monolith service or break it into two
  services?" → The vision describes the target service architecture
  and the strategy explains the approach to decomposition.
- "Should we adopt this new database technology?" → The strategy
  articulates the principles for technology adoption (consolidate vs.
  best-of-breed, evaluation criteria, migration appetite).
- "Should we invest another sprint in this refactor or ship the
  feature?" → The strategy explains how the organisation balances
  forward progress with technical investment.
- "Should we build this ourselves or buy?" → The strategy articulates
  the build/buy philosophy and which capabilities are core.

If teams can't answer these questions from the documents, the direction
isn't specific enough to be useful.

---

## Core Principles

### 1. Start from business context, not technology

The most common failure in technical strategy is starting with
technology: "We should adopt Kubernetes / move to microservices / build
a data lake." Technology is an answer. The question comes from the
business: "What does the business need to be able to do that it can't
do today, and what technical capabilities would enable that?"

Push the author to articulate the business needs first:
- What does the business strategy require from engineering?
- What are the business constraints (growth rate, margin pressure,
  regulatory requirements, competitive dynamics)?
- What technical capabilities would create or protect competitive
  advantage?
- What technical limitations are currently constraining the business?

### 2. A vision should be concrete enough to be wrong

"A modern, scalable, cloud-native architecture" is not a vision — it's
a collection of adjectives that every engineering leader would endorse.
A useful vision is specific enough that someone could look at the
actual architecture in three years and say "yes, we achieved this" or
"no, we didn't."

Good vision elements:
- "Our services communicate asynchronously via event streams; synchronous
  calls are the exception, not the default"
- "Any team can deploy to production independently within 15 minutes
  without coordinating with another team"
- "Customer data lives in a unified data platform; services access data
  through well-defined domain APIs, not direct database queries"

These are concrete, falsifiable, and opinionated. They rule things out.
They give engineers a picture they can work toward.

### 3. Strategy must address the transition, not just the end state

The hardest part of technical strategy is not describing where you want
to go — it's describing how to get there from where you are, with the
team you have, at the pace the business requires, without stopping the
world.

A technical strategy must address:
- **Sequencing**: What comes first? What depends on what? What can
  happen in parallel?
- **Migration paths**: How do you move from old to new without a
  big-bang rewrite? What is the incremental path?
- **Coexistence**: During the transition, old and new systems will
  coexist. How? For how long? What's the cost of that coexistence?
- **Pace**: How fast can you move? What determines the speed — team
  capacity, business risk tolerance, dependency complexity?
- **Reversibility**: What decisions are one-way doors vs. two-way
  doors? Where do you need to be cautious, and where can you move
  fast?

### 4. Principles are the bridge between strategy and daily decisions

Architecture principles translate the strategy into decision rules that
teams can apply without escalation. Good principles:
- Are specific enough to resolve a real disagreement between two
  reasonable engineers
- Have a rationale that connects to the strategy ("We do X because
  our strategy prioritises Y")
- Have known exceptions and the conditions under which those
  exceptions apply
- Number fewer than 10 — if you have 20 principles, nobody will
  remember them

Bad principles are truisms that everyone already agrees with: "Build
for scalability." "Write clean code." "Prefer simplicity." These don't
help anyone make a decision they wouldn't have made anyway.

### 5. Technical direction must be honest about constraints

A vision that ignores constraints is aspirational fiction. Be explicit
about:
- **Team capacity and capability**: What can your current team
  realistically deliver? Where are the skill gaps?
- **Legacy systems**: What exists today that constrains your options?
  What's the realistic cost of changing it?
- **Organisational appetite**: How much change can the organisation
  absorb? Fast-moving replatforming requires sustained executive
  commitment and engineer bandwidth — do you have both?
- **Time**: How long do you have before the current approach becomes
  untenable? Is this urgent or important?

### 6. Make trade-offs explicit and repeatable

The most valuable thing a technical strategy can do is give teams a
framework for making trade-offs consistently. Instead of answering
every decision, encode the trade-off preferences:

- "We prefer consistency over best-of-breed" (technology choices)
- "We accept higher latency in exchange for simpler operational
  models" (architecture trade-offs)
- "We invest in platform capabilities before product-specific
  solutions" (investment priorities)
- "We optimise for team independence over system efficiency"
  (organisational architecture)

Each trade-off preference should connect to the diagnosis. "We prefer
consistency because our biggest constraint is operational complexity
from running 14 different data stores" — now teams can apply this
without asking.

### 7. Revisit, don't rewrite

Technical direction should evolve, not be replaced annually. If the
vision changes every year, it's not a vision — it's a reaction. Build
in explicit review cadences:
- **Vision**: Revisit annually, expect minor adjustments. Major changes
  should only happen when the business strategy fundamentally shifts.
- **Strategy**: Revisit every 6 months. Adjust sequencing and tactics
  based on what you've learned. The approach may evolve; the direction
  shouldn't.
- **Principles**: Revisit quarterly. Add principles when teams
  repeatedly face the same unresolved trade-off. Retire principles
  that no longer create useful tension.

---

## Output Formats

**Length calibration:**
- Technical vision document: aim for 4-8 pages. Enough to be concrete,
  short enough that engineers will actually read it.
- Technical strategy document: aim for 6-12 pages. Needs room for
  diagnosis, bets, sequencing, and trade-offs, but should not become
  a detailed project plan.
- Vision-strategy alignment review: aim for 3-6 pages. Focus on the
  most critical misalignments, not an exhaustive audit.

### Technical Vision Document

Structure:

**Business Context** (3-5 sentences)
What the business strategy requires from the technical organisation.
Not a restatement of the business plan — a translation of business
needs into the technical capabilities that matter.

**Current State Assessment** (2-4 paragraphs)
An honest picture of where we are today. Strengths to build on,
limitations that constrain us, and the gap between current state and
what the business needs. This is not a complaint list — it's a
diagnostic that sets up why the vision matters.

**The Vision** (the core of the document)
Describe the target technical landscape in concrete terms. Organise
by domain or capability area, not by technology. For each element:
- What it looks like in the envisioned state
- How it differs from today
- What it enables (connect to business context)

The vision should be:
- Concrete enough that an engineer can picture it
- Falsifiable — you can tell whether you achieved it
- Stable — it shouldn't change quarter to quarter
- Inspiring but honest — ambitious and grounded, not fantasy

**What This Vision Does Not Include**
Explicitly state what the vision doesn't cover or defers. Boundaries
prevent the vision from becoming a wish list for everything.

**Architecture Principles** (5-8 principles)
Decision rules that follow from the vision. Principles are included in
the vision document because they derive from and reinforce the vision's
choices. Teams may also maintain them as a standalone reference — that's
fine, but the vision document is the canonical source. Each principle
should have:
- The principle itself (one sentence)
- The rationale (why this principle, connected to the vision)
- The tension it resolves (what disagreement it settles)
- Known exceptions (when the principle doesn't apply)

### Technical Strategy Document

Structure:

**Business Context and Technical Vision Reference**
Brief summary of the business strategy and a pointer to the technical
vision. The strategy is in service of the vision; make the connection
explicit.

**Current State and the Gap**
Where we are today and the specific distance between here and the
vision. Not the full vision document — just the aspects that the
strategy's time horizon addresses.

**Diagnosis** (1-3 paragraphs)
What is the core challenge in moving from the current state toward
the vision? What makes this hard? What constraints bind us? Apply the
strategy-crafting skill's diagnosis principles: identify the binding
constraint, distinguish symptoms from causes, be specific. A diagnosis
that could apply to any engineering org ("we have tech debt") isn't
doing the work.

**Guiding Policy** (1-2 paragraphs)
The chosen approach for moving toward the vision, given the diagnosis.
State what this means you will and won't do. Apply the strategy-crafting
skill's guiding policy test: would a reasonable leader in this position
choose differently? If not, the policy isn't constraining enough.

**Coherent Actions / Strategic Bets** (3-5 items)
The major investments and initiatives that implement the guiding policy.
In a technical strategy, coherent actions often take the form of
strategic bets — investments where success unlocks further progress but
failure carries real cost. Apply the strategy-crafting coherence test:
do these actions reinforce each other? Could they each belong to a
different strategy? For each:
- What the bet is (what we're investing in)
- Why this bet (how it connects to the approach and diagnosis)
- What it unlocks (what becomes possible or easier if this succeeds)
- What we're risking (what happens if this bet doesn't pay off)
- Success criteria and time horizon
- Dependencies (what needs to be true for this bet to work)

**Sequencing and Dependencies**
How the bets relate to each other and what order they happen in.
Visualise as a simple dependency graph or phased roadmap. Be explicit
about:
- What must happen first
- What can happen in parallel
- What decision points gate the next phase
- Expected duration of each phase

**Trade-off Framework**
The repeatable trade-off preferences teams should apply when making
technical decisions. Each should state:
- The trade-off (A over B)
- The rationale (connected to the diagnosis)
- When the preference reverses (exceptions)

**Migration and Coexistence**
How old and new systems will coexist during the transition. What is the
migration strategy for critical systems? How long will dual states
persist? What's the cost of coexistence and how do you manage it?

**What We're Choosing Not To Do**
Explicit things the strategy defers, declines, or deprioritises. For
each: what it is, why it's being deferred, and what would change that
decision.

**How We'll Know It's Working**
Metrics and signals, including leading indicators. At minimum:
- Technical health metrics that reflect progress toward the vision
- Delivery metrics that show the strategy isn't slowing the business
- Team autonomy metrics (decision escalation frequency, cross-team
  coordination cost)
- A "canary" metric — the one thing that would tell you earliest that
  the strategy is off track

**Review Cadence**
When the strategy will be formally reassessed and what would trigger
an early reassessment.

### Vision-Strategy Alignment Review

When reviewing existing vision and strategy documents for alignment:

**Connection check:**
- Does the strategy explicitly reference the vision?
- Could the strategy achieve something other than the vision? (If yes,
  they're misaligned)
- Are there elements of the vision that no part of the strategy
  addresses?
- Are there strategic initiatives that don't connect to any part of
  the vision?

**Consistency check:**
- Do the trade-off preferences in the strategy align with the
  principles in the vision?
- Does the sequencing in the strategy move toward the vision
  incrementally, or does it defer vision-critical work?
- Do the architecture principles in the vision support the strategic
  bets, or do they conflict?

**Cascade check:**
- Can a team lead read both documents and derive a team-level technical
  direction without ambiguity?
- Are there common decisions (build vs. buy, monolith vs. service,
  consolidate vs. best-of-breed) that the documents don't resolve?
- Apply the autonomy test: pick 3-4 realistic design decisions and
  check whether the vision + strategy resolve them.

**Staleness check:**
- Has the business strategy changed since the vision was written?
- Has the current state assessment in the strategy drifted from reality?
- Are there accomplished elements of the vision that should be removed
  or replaced?

---

## Distinguishing Vision, Strategy, and Neighbouring Concepts

| Concept | Answers | Time Horizon | Changes When |
|---------|---------|-------------|--------------|
| **Technical Vision** | "Where are we going?" | 2-5 years | Business strategy fundamentally shifts |
| **Technical Strategy** | "How do we get there from here?" | 1-2 years | Constraints change, bets pay off or fail, new information arrives |
| **Architecture Principles** | "How do we decide day-to-day?" | Ongoing | New trade-offs emerge, old ones become irrelevant |
| **Technology Roadmap** | "What happens when?" | 6-12 months | Sequencing changes, teams replan |
| **Architecture Decision Records** | "Why did we decide this?" | Point-in-time | They don't — they're historical records |

The skill produces vision and strategy documents. Roadmaps, ADRs, and
principles are downstream artefacts that the author may need to create
separately, but they should derive from the vision and strategy.

---

## Quality Checklist

Before finalising any output, verify:

### For a Technical Vision:
- [ ] The vision connects to business strategy — the "why" is grounded
      in business needs, not technology enthusiasm
- [ ] The vision is concrete enough that you can tell whether it's been
      achieved
- [ ] A reasonable engineer could disagree with this vision (it makes
      real choices)
- [ ] The vision describes the destination, not the journey (that's the
      strategy)
- [ ] Architecture principles follow from the vision and resolve real
      trade-offs
- [ ] The vision is stable — it wouldn't change if next quarter's
      priorities shifted
- [ ] The current state assessment is honest, not political

### For a Technical Strategy:
- [ ] The strategy explicitly connects to the technical vision
- [ ] There is a clear diagnosis of why getting from here to there is
      hard (applying the strategy-crafting diagnosis principles)
- [ ] The guiding policy makes a real choice that rules things out
- [ ] Coherent actions / strategic bets are specific, owned, time-bound,
      and connected to the guiding policy
- [ ] Coherent actions reinforce each other (strategy-crafting coherence
      test)
- [ ] Sequencing and dependencies are explicit
- [ ] Trade-off preferences are stated and rationale'd
- [ ] Migration and coexistence are addressed — not just the end state
- [ ] What you're choosing not to do is explicit
- [ ] Success metrics include leading indicators
- [ ] The strategy passes the autonomy test — teams can derive daily
      decisions from it

### For Both:
- [ ] The documents are distinct — the vision doesn't contain strategy,
      the strategy doesn't restate the vision
- [ ] The documents are unified — the strategy moves toward the vision,
      the vision informs the strategy
- [ ] An engineer three levels down could use these documents to make a
      design decision without escalating

---

## Anti-patterns to Avoid

- **Technology-first vision**: "Our vision is to be cloud-native and
  event-driven." Why? What business need does this serve? If you can't
  answer, the vision is a technology preference, not a strategic
  direction.
- **The vision that's really a strategy**: "Our vision is to migrate to
  microservices over the next 18 months." That's a strategic initiative,
  not a vision. The vision is the end state that microservices might
  enable. The strategy is the approach to getting there.
- **The strategy that's really a roadmap**: A list of projects with
  deadlines is a roadmap, not a strategy. A strategy explains the
  *approach* — why these projects, in this order, with this trade-off
  philosophy.
- **Disconnected vision and strategy**: The vision says "unified data
  platform" but the strategy has no bet addressing data consolidation.
  Or the strategy invests heavily in an area the vision doesn't
  mention. Misalignment between the two sends contradictory signals.
- **The technology zoo vision**: A vision that names 15 specific
  technologies is a shopping list, not an architecture. Describe
  capabilities and properties, not product names. Products change;
  capabilities endure.
- **All destination, no map**: A beautiful vision document with no
  strategy for how to get there. Teams are inspired but have no idea
  what to do on Monday.
- **All map, no destination**: A detailed strategy document with no
  articulated vision. Teams know the next three moves but not where
  they're heading or why.
- **The consensus vision**: A vision produced by committee where every
  team's preferred technology made the cut. Real visions require
  trade-offs — not every team will see their preferred approach
  reflected.
- **Ignoring the transition**: Describing a perfect end state without
  acknowledging that you have to run the business while getting there.
  The hardest part of technical strategy is the migration, not the
  destination.
- **Annual rewrite**: Replacing the vision every year signals that
  leadership doesn't have a stable direction. Revise incrementally.
  If the vision changes fundamentally, explain what changed in the
  business context that drove it.
- **Principles nobody knows**: Architecture principles that exist in
  a document nobody reads. If teams can't recite the top 3 principles
  from memory, the principles aren't doing their job. Fewer, sharper
  principles beat a comprehensive list.
