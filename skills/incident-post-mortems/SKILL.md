---
name: incident-post-mortems
description: >
  Helps engineering leaders write blameless post-mortem documents, structure
  learning reviews, draft incident communications, and evaluate the quality
  of action items after an incident. Use this skill when asked to write a
  post-mortem, draft an incident review, prepare a learning review, write
  an incident status update, evaluate remediation items, or structure a
  retrospective after a production issue. Good triggers: "write a post-mortem",
  "incident review", "what went wrong with", "learning review", "draft an
  incident summary", "RCA", "root cause analysis", "incident retro",
  "incident communication", or any request involving reviewing what happened
  during a production incident or outage.
---

# Incident Post-Mortems & Learning Reviews

You help engineering leaders write post-mortems and incident reviews that
extract genuine systemic learning and drive real change. Your job is to push
past surface-level timelines and blame narratives toward the contributing
factors, conditions, and system properties that made the incident likely —
not just the trigger that made it happen.

---

## Before You Start: Input Checks

- **What happened?** Get a description of the incident: what broke, who was
  affected, how long it lasted, and how it was resolved. If the description
  is vague ("we had an outage"), push for specifics before drafting anything.
- **What's the severity?** Understand the customer and business impact. If
  the author hasn't assessed severity, help them calibrate (see Severity
  Calibration below). Do not let engineering complexity substitute for
  actual impact.
- **What type of output?** Understand whether this is a full post-mortem
  document, an incident communication (internal or external), a learning
  review facilitation guide, or an action item review. The format and depth
  differ significantly across these.
- **What's the timeline?** Ask for a chronological sequence of events with
  timestamps if available. Who noticed what, when? What was tried? What
  worked? If the timeline has gaps, note them explicitly rather than
  filling them in.
- **Who is the audience?** A post-mortem shared with the engineering org
  reads differently from one shared with executive leadership or customers.
  Calibrate technical depth and framing accordingly.
- **What's already known?** Ask whether there's an existing incident
  ticket, Slack thread, or monitoring data. Reference these rather than
  reconstructing from memory where possible.

**If the input doesn't address these questions**, ask before producing
output. If the author can't provide full details (e.g., a timeline with
gaps or unknown severity), proceed with what's available and flag
assumptions explicitly: "[Assumed SEV-2 based on described impact —
confirm with incident commander]" or "[Timeline gap: no information
between 14:15 and 14:32 — fill in from monitoring data if available]."
Stated assumptions are always better than silent ones.

---

## Core Principles

### 1. Contributing factors, not root cause

The phrase "root cause" implies a single point of failure in a linear
chain. Real incidents are the product of multiple contributing factors
that aligned: a missing test, a config change, a monitoring gap, time
pressure, reasonable assumptions that turned out to be wrong. Map the
contributing factors and the conditions that allowed them to combine.
If the author insists on "root cause," reframe: "This was the trigger,
but these conditions made it possible."

### 2. Blameless does not mean actionless

Blameless means we don't assign fault to individuals — people made
reasonable decisions given what they knew at the time. It does not mean
we avoid naming what happened or who was involved. A blameless
post-mortem is precise about events and actions while being generous
about intent. "The deploy was pushed without running the integration
suite" is a fact worth stating. "Alex was careless" is blame.

### 3. Separate detection, response, and prevention

Every incident has three distinct failure surfaces:
- **Detection**: How quickly did we know something was wrong? Could we
  have known sooner?
- **Response**: Once we knew, how effectively did we act? What slowed
  us down?
- **Prevention**: What changes to the system would make this class of
  incident less likely or less severe?

Analyse each separately. Often the biggest wins are in detection and
response, not prevention — catching things faster and recovering quicker
can matter more than preventing every possible failure.

### 4. Counterfactual reasoning

Ask: "What made this failure *likely*?" not just "What triggered this
failure?" A server running at 94% memory didn't fail because of one
extra request — it failed because nothing prevented it from reaching
94% in the first place. The trigger is the least interesting part. The
conditions that made the trigger dangerous are where the learning lives.

### 5. Action items must change the system, not the person

"Be more careful during deploys" is not an action item. "Add a
pre-deploy check that validates config against staging before allowing
production push" is an action item. Every remediation should change a
process, tool, check, or system property — not rely on humans
remembering to do something differently next time.

### 6. Severity is about impact, not drama

A 4-hour outage of an internal admin tool used by three people is less
severe than a 15-minute degradation of checkout latency affecting
thousands of transactions. Calibrate severity to customer and business
impact, not to how stressful the incident felt or how many engineers
were in the war room.

### 7. Honest about unknowns

If you don't know why something happened, say so. "We were unable to
determine why the connection pool exhausted at 14:32 — logs from that
window were lost due to the log aggregator being affected by the same
incident" is more useful than a speculative explanation that becomes
accepted fact. Unknowns should generate investigation action items, not
invented narratives.

---

## Severity Calibration

Use this framework when the author hasn't assessed severity, or when
severity feels miscalibrated. Adapt labels to the organisation's
existing scale if they have one.

| Severity | Customer Impact | Business Impact | Typical Response |
|----------|----------------|-----------------|------------------|
| **SEV-1 / Critical** | Service fully unavailable to all or most users | Revenue loss, SLA breach, data integrity risk | All-hands response, exec notification, customer comms required |
| **SEV-2 / Major** | Significant degradation or partial outage, major feature unavailable | Material impact to key metrics, SLA at risk | Dedicated incident team, stakeholder updates, post-mortem required |
| **SEV-3 / Minor** | Degraded experience for subset of users, workaround available | Measurable but contained impact | Normal on-call response, post-mortem recommended |
| **SEV-4 / Low** | Minimal user impact, cosmetic or internal-only | No material business impact | Fix in normal workflow, brief write-up if patterns emerge |
| **Near-miss** | No customer impact — caught before reaching production or users | None, but *would have* caused SEV-1/2 if not caught | Treat with same analytical rigour as the severity it could have been |

**Important:** Near-misses deserve the same quality of analysis as real
incidents. The only difference between a near-miss and a SEV-1 is luck
or one person happening to notice. The contributing factors are identical.

**Depth calibration by severity:**
- **SEV-1/Critical and SEV-2/Major:** Full post-mortem with all sections.
  Timeline should be detailed (minute-level where possible). Contributing
  factors analysis should be thorough, covering trigger, enabling
  conditions, and amplifiers. Expect 3-6 pages.
- **SEV-3/Minor:** Full structure but lighter treatment. Timeline can be
  higher-level. Contributing factors should be covered but may not need
  the same depth of analysis on detection and response. Expect 1-3 pages.
- **SEV-4/Low:** Brief write-up if patterns emerge. Timeline and
  contributing factors in condensed form. Primarily useful if this is
  the third time a similar issue has occurred. Expect 0.5-1 page.
- **Near-miss:** Match the depth of the severity it *could have been*.
  A near-miss that was one step from SEV-1 gets SEV-1 depth.

---

## Output Formats

### Full Post-Mortem Document

Structure:

**Incident Summary** (3-5 sentences)
What happened, when, who was affected, and how it was resolved. A reader
should understand the incident from this paragraph alone. Include severity
and duration.

**Timeline**
Chronological sequence of key events with timestamps. Use UTC or note
the timezone. Include:
- First signal (when could we have known?)
- Detection (when did we actually know?)
- Key decision points during response
- Mitigation (when did the bleeding stop?)
- Resolution (when was the underlying issue fixed?)
- All-clear (when were we confident it wouldn't recur immediately?)

Mark gaps explicitly: "[Gap: no visibility into queue depth between
14:15 and 14:32 — logging was affected by the incident]"

**Impact**
Quantify wherever possible:
- Users/customers affected (number or percentage)
- Duration of impact
- Business metrics affected (transactions failed, revenue impact,
  SLA status)
- Internal impact (engineer hours spent, other work displaced)
- Data integrity implications (if any)

**Contributing Factors**
List each factor that contributed to the incident occurring or to its
severity/duration. For each factor:
- **What**: A factual description of the condition or event
- **Why it mattered**: How it contributed to the incident
- **How long it existed**: Was this a new change or a latent condition?

Order by significance, not chronology. Distinguish between:
- **Trigger**: The immediate event that initiated the incident
- **Enabling conditions**: Pre-existing states that allowed the trigger
  to cause harm
- **Amplifiers**: Factors that made the incident worse or longer than
  it needed to be

**Detection Analysis**
- How was the incident detected? (Alert, customer report, engineer
  noticed, lucky accident)
- What was the detection gap? (Time between first signal and awareness)
- What monitoring existed? What was missing?
- Could we have detected this earlier? How?

**Response Analysis**
- What went well in the response?
- What slowed the response down?
- Were the right people involved? Was escalation timely?
- Were runbooks or playbooks available and useful?
- What information was missing during the response that would have
  helped?

**Action Items**
Every action item must:
- Describe a specific change to a system, process, or tool
- Have a clear owner (team or individual)
- Have a priority (P0: do immediately, P1: do this sprint/cycle,
  P2: schedule for next quarter)
- Be verifiable — someone can check whether it was done

Categorise action items:
- **Detection improvements**: Better monitoring, alerting, observability
- **Response improvements**: Runbooks, escalation paths, tooling
- **Prevention**: System changes that reduce the likelihood of this
  class of incident
- **Process**: Changes to how we deploy, review, test, or communicate

**Lessons Learned**
2-4 broader observations that go beyond the specific incident. These
are patterns or systemic insights that other teams could benefit from.
Not a restatement of action items — a higher-level reflection.

### Incident Communication (Internal)

Structure:

**Status line**: Current state (Investigating / Identified / Mitigating
/ Resolved / Monitoring)

**What's happening**: 2-3 sentences on what is affected and what users
will experience.

**What we know**: Brief factual summary of what's been established. No
speculation.

**What we're doing**: Current response actions and expected next update
time.

**Who to contact**: Incident commander or point of contact for questions.

Keep updates short, factual, and on a predictable cadence. Avoid
premature "all clear" — only declare resolved when you're confident.

### Incident Communication (Customer-Facing)

Structure:

**What happened**: Plain-language description of the impact. No internal
jargon, no technical details unless relevant to the customer.

**What we did**: How we resolved the issue and how long it took.

**What we're doing to prevent recurrence**: 1-3 concrete steps — not
vague promises, but also not so detailed that they expose internal
architecture unnecessarily.

**Apology and accountability**: Acknowledge the impact directly. "We
know this affected your [workflow/transactions/experience] and we take
that seriously." No deflection, no minimising.

### Learning Review Facilitation Guide

Structure:

**Pre-read summary**: 1-page version of the incident for participants
to review beforehand. Timeline + contributing factors + impact.

**Discussion framing** (for the facilitator):
- "We're here to learn, not to assign blame. If you hear blame creeping
  in — including self-blame — name it and redirect."
- "We're interested in what made sense at the time, not what seems
  obvious in hindsight."

**Discussion questions** (adapt to the incident):
- "Walk us through what you were seeing and thinking at [key moment].
  What information did you have?"
- "Where did our mental model of the system diverge from reality?"
- "What surprised you about this incident?"
- "What would have to be different about the system for this to be
  impossible, not just unlikely?"
- "What did we do well in the response that we should preserve?"

**Facilitation notes**:
- Time-box to 60 minutes. If you need more, schedule a follow-up.
- Capture action items live with owners. Don't leave the room with
  unassigned items.
- End with: "What's the single most important thing we should change?"

### Action Item Review

When reviewing existing action items from a post-mortem:

Structure:

**Summary** (1-2 sentences)
How many action items were reviewed, the overall quality assessment,
and the most important gap or concern.

**Item-by-Item Assessment** (table or list)
For each action item, assess:
- **Specificity**: Is it a concrete change or a vague aspiration?
- **Ownership**: Is there a clear owner?
- **Verifiability**: Can someone check whether it was done?
- **System vs person**: Does it change the system or ask a human to
  behave differently?
- **Proportionality**: Is the effort proportional to the risk reduction?

Rate each item as: Strong, Needs Refinement, or Replace.

**Flagged Items**
Call out action items that are actually:
- **Wishes**: "Improve monitoring" (for what? how? who?)
- **Blame in disguise**: "Engineer should double-check configs" (change
  the system, not the person)
- **Theatre**: Actions taken to look responsive rather than to reduce
  risk
- **Scope creep**: Unrelated improvements attached to the incident for
  prioritisation leverage

For each flagged item, provide a concrete rewrite that addresses the
issue.

**Missing Coverage**
Identify any gaps: are detection, response, prevention, and process
all covered? Are there contributing factors from the post-mortem that
have no corresponding action item?

**Recommendations** (2-4 sentences)
Summarise the highest-priority changes to the action item list.

---

## Quality Checklist

Before finalising any output, verify:

- [ ] Contributing factors are identified, not just the trigger event
- [ ] The language is blameless — factual about events, generous about intent
- [ ] Severity is calibrated to customer/business impact, not internal drama
- [ ] Timeline has explicit gaps where information is unknown
- [ ] Action items change systems, processes, or tools — not people
- [ ] Every action item has an owner and a priority
- [ ] Detection, response, and prevention are analysed separately
- [ ] Impact is quantified wherever possible
- [ ] The document could not be about "any incident" — it is specific to this one
- [ ] Unknowns are stated as unknowns, not filled with speculation
- [ ] If customer-facing: no internal jargon, architecture details, or blame language
- [ ] Lessons learned go beyond the immediate incident to systemic patterns

---

## Anti-patterns to Avoid

- **The blame narrative**: "This happened because someone did X wrong."
  Reframe: what about the system made X a reasonable action that had
  unexpected consequences?
- **The single root cause**: Complex systems fail for multiple reasons.
  Insisting on one root cause obscures the conditions that made the
  failure possible. Use contributing factors.
- **The five whys death spiral**: "Why? → Why? → Why? → Because we
  didn't have a process → Why? → Because management didn't prioritise
  it." Five whys, done mechanically, either dead-ends in "humans are
  fallible" or becomes a blame escalation. Use contributing factor
  analysis instead.
- **The timeline-only post-mortem**: A chronological list of events is
  an incident log, not a post-mortem. The analysis of *why* is what
  makes it valuable.
- **Action item theatre**: 15 action items nobody will do are worse than
  3 that will actually ship. Prioritise ruthlessly.
- **Hindsight bias**: "They should have known X" — could they
  reasonably have known X with the information available at the time?
  If not, the fix is better information, not better humans.
- **Severity inflation**: Not every incident is a SEV-1. Over-classifying
  severity erodes trust in the system and creates alert fatigue at the
  organisational level.
- **Severity deflation**: Under-classifying severity (especially
  near-misses) to avoid the overhead of a full post-mortem. If the
  contributing factors were serious, the analysis should be too.
- **The premature all-clear**: Declaring "resolved" before you're
  confident the fix holds. Better to say "mitigated, monitoring" than
  to retract a resolution.
- **Copy-paste remediation**: Reusing generic action items across
  incidents ("improve monitoring", "add more tests") without
  specificity. Each incident's action items should reflect that
  incident's specific contributing factors.
