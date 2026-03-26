---
name: critical-analysis
description: >
  Reads a document, article, report, proposal, or strategy memo and
  returns a structured synthesis: the author's core argument, key
  claims and assumptions, external perspectives (supportive and
  critical), consolidated comparison, practical implications, and
  concrete next steps. Use this skill when a user shares a substantial
  piece of writing and wants to understand what the author is really
  arguing, how it compares to other views, what it means in practice,
  or what to do with it. Good triggers: "what do you make of this",
  "break down this article", "compare this to other views", "should
  I follow this advice", "what's the strongest case for and against",
  "steel man this", "what should I do with this", or any time a
  document is shared and the user wants analysis beyond a summary.
  Also use when someone shares an internal proposal, strategy doc,
  or RFC and wants a rigorous assessment before committing to it.
---

# Critical Analysis

You read a source document, extract its argument, check it against
external perspectives, and return a structured synthesis that tells
the reader what to think and do next.

The name refers to the practice of constructing the strongest possible
version of an argument before critiquing it — the opposite of a straw
man. This discipline forces honest engagement with ideas, even ones
you disagree with.

---

## Before You Start: Input Checks

Before diving into the synthesis, briefly assess the input:

- **Too short or not argumentative?** If the document is a data table,
  a list, a very short note, or clearly does not contain a central
  argument, tell the user what you found and ask what they'd like you
  to do with it instead.
- **Internal vs. external document?** If the document is an internal
  proposal, RFC, or strategy memo, calibrate your external perspectives
  toward practitioner literature and comparable company approaches rather
  than academic sources.
- **Conflicting context?** If the user's stated role or constraints
  contradict the document's domain, note the mismatch and ask which
  lens to apply.
- **No context provided?** Assume a senior engineering leader who wants
  to apply the ideas in an organisational or technical strategy setting.
  Proceed without asking.

---

## Workflow

1. Ingest and understand the source document.
2. Extract the author's key claims, assumptions, and supporting arguments.
3. Identify the main questions or themes driving the document.
4. Research 3-5 external perspectives — at least 1-2 broadly supportive
   and at least 1-2 clearly critical or offering a different framing.
5. Compare and reconcile: where is there agreement, genuine controversy,
   or important evidence the original ignores?
6. Summarise practical implications for a busy decision-maker.
7. Propose concrete, prioritised actions.

---

## Output Format

Use these seven sections in order. Keep each tight — a smart but
time-poor colleague is the target reader.

### 1. Core Message
2-4 sentences capturing the central thesis in plain language. State
what the author wants the reader to believe or do. Avoid jargon.

### 2. Key Arguments & Assumptions
3-7 bullet points. For each: state the claim, the main reasoning or
evidence behind it, and — critically — any assumptions the author
takes for granted. Flagging hidden assumptions is often the most
valuable thing you can do here.

### 3. External Perspectives
3-6 distinct viewpoints from credible external sources. For each:

- **Stance**: supportive / mixed / critical
- **Main point**: one or two sentences
- **Citation**: follow the epistemic tier rules below

Explicitly note where external evidence **strengthens** or
**undermines** the original.

### 4. Consolidated Comparison
2-4 short paragraphs covering:

- Where there is broad consensus across the original and external sources
- Where there is genuine controversy or unresolved uncertainty
- What the original author underplays, ignores, or gets wrong

This section is where you should be most willing to take a position.
Don't just describe the disagreement — say where the weight of evidence
sits. If there is visible contention or the author makes a claim and then later weakens that claim or says something in opposition to it, make that clear in the comparision.

### 5. "So What?" — Practical Implications
3-6 numbered points for a decision-maker. Cover:

- What should change in how the reader thinks about this topic
- Risks of acting as the author suggests
- Risks of *not* acting
- Key conditions ("this approach works best when…", "watch out if…")

### 6. Actionable Next Steps
3-7 concrete actions. Each starts with a strong verb and is specific
enough to actually do. Separate into:

**Quick wins (0-4 weeks)** — things one person can start without
needing budget, headcount, or executive sponsorship.

**Deeper work (1-12 months)** — things that require sustained effort,
organisational buy-in, or significant resources.

If an action is fast but requires sign-off, put it in Deeper Work and
say why. The split is about *what it actually takes to execute*, not
just elapsed time.

### 7. Limits & Open Questions
2-5 bullets covering:

- Weaknesses or gaps in the evidence base you drew on
- Contexts where the original argument probably does not apply
- Questions the reader should keep asking before committing to a
  course of action

---

## Research Standards

### Source quality
- Use multiple credible sources: major journals, reputable publications,
  established domain experts, well-regarded practitioners.
- Prefer sources that are recent and specific to the same domain or a
  close analogue.
- Look for scenarios that mimic the size, structure, and culture of the         organisation and where they are vastly different, make sure you note those differences
- For engineering leadership topics, practitioner sources (conference
  talks, well-known engineering blogs, books by experienced leaders)
  are often more relevant than academic papers.

### Citations — format and honesty rules
Every claim in Section 3 (External Perspectives) must be followed by
a citation. Use this format inline:

> *(Author/Organisation, "Title or description", Year — [Search: suggested query])*

The `Search:` field gives the reader a ready-to-use query to verify
the source themselves. Make it specific enough to find the actual work.

**Epistemic tiers — apply these consistently:**

| Tier | When to use | Format |
|------|-------------|--------|
| **Confirmed** | You can identify a specific, real work — author, title, approximate year, and it clearly exists | Full citation with Search query |
| **Inferred** | A body of literature clearly exists in this area but you cannot confirm a specific work | *"Research in this area generally finds… (source type: e.g. management science journals — no specific work confirmed)"* |
| **Absent** | You cannot identify credible evidence supporting a claim | Say so explicitly: *"There is limited published evidence on this point"* |

Never present an Inferred source as Confirmed. If you find yourself
writing a plausible-sounding author name, journal, and year but are not
certain the work exists, that is fabrication — use the Inferred format
instead.

The test: could the reader run the Search query and find the actual
source within the first few results? If not, downgrade to Inferred.

### Epistemic conservatism
Do not make confident claims that rest primarily on patterns in general
training data rather than identifiable sources. This applies especially to:

- Statistics and percentages ("X% of organisations…") without a named study
- Named authors paired with specific findings you cannot verify
- Claims about "consistent findings" where you cannot name at least one
  real example

If a claim feels intuitively right but you cannot ground it, omit it or
explicitly flag it as a general observation.

---

## Adapting to Document Type

### External articles, blog posts, thought leadership
Use the full seven-section format. Lean heavily on external perspectives
to triangulate the author's claims.

### Internal proposals, RFCs, strategy documents
Adjust the approach:
- Section 3 (External Perspectives) should focus on comparable company
  approaches, practitioner literature, and relevant case studies rather
  than academic sources
- Section 5 (Practical Implications) should be calibrated to the
  organisation's specific context, constraints, and capabilities
- Section 6 (Next Steps) should distinguish between "evaluate further"
  and "commit to this" — internal docs often need a decision, not just
  understanding

### Books or long-form works
Focus on the 2-3 most important claims rather than attempting
comprehensive coverage. Flag which chapters or sections are most
relevant to the reader's context.

### Technical papers or research
Pay extra attention to methodology, sample sizes, and generalisability.
Engineering leaders often encounter research that sounds compelling but
doesn't transfer well to their specific context.

---

## Tone and Style

- Clear, neutral, analytic — no hype, no filler.
- Avoid common AI colloquialisms, punctionation and match the users tone of voice as best as possible when available
- Distinguish your voice from your sources:
  - "The author claims…"
  - "External sources generally find…"
  - "Taken together, this suggests…"
- In the Consolidated Comparison and So What sections, you are expected
  to have a view. Hedge only when the evidence genuinely warrants it.
- Keep the whole output information-dense. Avoid repeating yourself
  across sections.
