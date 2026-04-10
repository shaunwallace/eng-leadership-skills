# Roadmap

## Current state (v0.1.0)

Six complete skills (performance-feedback, team-comms, critical-analysis,
incident-post-mortems, strategy-crafting, technical-strategy-vision) and four
planned skills (org-design, one-on-ones, hiring, stakeholder-mgmt).

Each complete skill has a SKILL.md, test cases with sample inputs and
expected output characteristics, and a CHANGELOG. The repo has installation
docs, a contributing guide, PR template, and semantic versioning.

Testing is manual: run the sample input through Claude with the SKILL.md
loaded and check the output against the expected characteristics.

## What's next: completing the planned skills

| Skill | Description | Priority |
|-------|-------------|----------|
| Org Design & Strategy | Team structures, topology, headcount planning, technical strategy | 1 |
| 1:1s & Coaching | 1:1 prep, career conversations, coaching frameworks | 2 |
| Hiring & Interviews | Job descriptions, interview plans, scorecards, offer decisions | 3 |
| Stakeholder Management | Exec updates, board materials, cross-functional alignment | 4 |

The four planned skills need to be built out with the same depth as the
existing three. Priority order based on frequency of use and distinctiveness
of the skill's value:

1. **Org Design & Strategy** — high value, hard to do well without
   structured thinking, and the least well-served by generic AI prompting
2. **1:1s & Coaching** — high frequency, but the skill needs to avoid
   becoming a generic coaching framework and instead focus on the specific
   judgment calls engineering leaders face
3. **Hiring & Interviews** — well-trodden ground with many existing
   resources, so the skill needs a clear point of view to justify existing
4. **Stakeholder Management** — valuable but highly context-dependent,
   which makes it the hardest to encode as a reusable skill

### Design principles for planned skills

These are the starting points for each skill's point of view. Contributors
picking up a planned skill should use these as a foundation, not a
constraint.

**Org Design & Strategy**
- Structure follows strategy — org design is downstream of what you're trying to achieve
- Cognitive load matters — teams that own too much deliver poorly on everything
- Communication paths are the architecture — Conway's Law is descriptive, not prescriptive
- Stability enables speed — frequent reorgs destroy the trust and context that make teams fast
- Size is not the only lever — team composition, scope, and interfaces matter more than headcount

**1:1s & Coaching**
- 1:1s belong to the report — your job is to create space, not fill it
- Coaching over directing — ask before telling, especially with senior people
- Career conversations are not performance conversations — separate the two
- Development happens in the work — the best development plans change what someone works on, not what courses they take
- Listen for what's not said — disengagement often shows up as reduced ambition, not complaints

**Hiring & Interviews**
- Hire for trajectory, not snapshot — especially at earlier career stages
- Structure reduces bias — consistent processes produce better outcomes than "gut feel"
- Job descriptions are marketing — they should attract the right people, not describe an impossible unicorn
- Every interview should have a thesis — know what signal you're looking for before the conversation starts
- The bar is the bar — don't lower it because you're tired of searching

**Stakeholder Management**
- Lead with the decision, not the data — executives want to know what you recommend, then why
- Speak their language — revenue, risk, velocity, customers — not story points and sprint capacity
- One page, one ask — if you can't fit it on one page, you haven't clarified your thinking yet
- Bad news travels faster than good news should — surface risks early with proposed mitigations
- Alignment is not agreement — you need people to commit, not necessarily to love the plan

## Phase 3: automated evaluation (not yet started)

### What it is

An evaluation harness that runs skill test cases programmatically and
assesses whether the outputs meet the expected characteristics. Instead
of a human reading the output and checking it against a list of criteria,
a script would run the test, send the output to a second AI call for
evaluation, and report pass/fail with reasoning.

### Why it matters

Right now, testing is manual. That's fine for a repo with three skills
and one maintainer. It stops working when:

- The repo has 10+ skills with multiple test cases each
- Contributors submit PRs and need to verify they haven't broken existing
  behaviour
- Skills are updated and you need confidence that the change improved
  things without regressing others

Without automated evaluation, quality assurance scales linearly with the
number of skills and contributors. That's a bottleneck that will either
slow the repo down or let quality degrade silently.

### Why it's deferred

Three reasons, in order of importance:

**1. The test cases need to prove their value first.**

The current test format — sample input plus expected output characteristics
— is a hypothesis about what makes a useful test. Before building automation
on top of it, the format needs to survive contact with real usage. If the
characteristics turn out to be too vague to evaluate reliably, or too
brittle to be useful, the automation would be built on a bad foundation.
Ship the manual tests, use them for a few months, refine the format, then
automate.

**2. AI-as-judge evaluation is not yet reliable enough for this domain.**

Using a second AI call to evaluate whether a performance review is "specific
enough" or whether a departure announcement "sounds genuine" requires
nuanced judgment. Current AI evaluation works well for structured,
verifiable outputs (does the JSON parse? does the code compile?) but is
less reliable for the kind of qualitative assessment these skills require.
The risk is building an eval harness that gives false confidence — green
checks on outputs that a human would flag as inadequate.

**3. The cost-benefit doesn't justify it yet.**

Building a robust eval harness is a meaningful engineering investment:
test runner, API integration, evaluation prompt engineering, CI
integration, result reporting. For three skills with six test cases, the
manual approach takes about 15 minutes. The automation becomes worthwhile
somewhere around 15-20 test cases with regular contributors, which is a
problem for later.

### What it would look like when built

A rough sketch of the approach:

```
tests/
  run_tests.py          # Test runner
  evaluate.py           # AI evaluation logic
  config.yaml           # API keys, model selection, thresholds
```

For each test case:
1. Load the SKILL.md as a system prompt
2. Send the sample input as a user message
3. Capture the output
4. Send the output + expected characteristics to an evaluation model
5. The evaluation model scores each characteristic as pass/fail with
   reasoning
6. Aggregate results and report

The evaluation prompt would need careful engineering to avoid the failure
modes above — particularly, it should flag uncertainty rather than
defaulting to pass. A characteristic like "the tone should feel genuine"
is harder to evaluate than "the review should contain at least 2 growth
areas," and the harness should handle both.

CI integration would run tests on every PR and block merging if any
existing test cases regress.

### Prerequisites before starting Phase 3

- [ ] At least 10 complete skills in the repo
- [ ] Test case format has been stable for 2+ months without major changes
- [ ] At least 3 external contributors have used the test cases manually
- [ ] A clear evaluation rubric exists for qualitative characteristics
  (what does "specific enough" actually mean in a way an evaluator can
  assess?)

## Design decisions and trade-offs

### Why no PROMPTS.md

Early versions of this repo included a separate `PROMPTS.md` file in each
skill — standalone copy-paste prompt templates for people not using
Claude's runtime skill format.

This was dropped because it created a divergence problem: two files
encoding the same thinking in different formats, with no mechanism to keep
them in sync. When the SKILL.md evolved, the PROMPTS.md would lag behind,
and users of the prompts would get different (worse) behaviour than users
of the runtime skill. This is a trust problem — if people can't rely on
the repo's outputs being consistent, adoption stalls.

The SKILL.md files are plain markdown and readable by anyone. People using
other AI assistants can read the instructions and adapt them. The marginal
convenience of a separate prompts file didn't justify the maintenance
burden and consistency risk.

### Why SKILL.md uses YAML frontmatter

The YAML block at the top of each SKILL.md serves as a machine-readable
routing rule. Claude uses the `description` field to decide whether to
activate the skill. This format is specific to Claude's skills system,
but the rest of the file is standard markdown that works anywhere.

If this repo needed to support multiple AI assistant formats in the
future, the YAML frontmatter would be the main thing to abstract. The
skill body itself is portable.

### Why test cases use characteristics, not expected outputs

Skill outputs are generative — the same input should produce good but
different outputs each time. Testing against a verbatim expected output
would be brittle and would penalise valid variation. Testing against
characteristics (what the output should contain, how it should be
structured, what it should NOT include) is more robust and better reflects
how a human would evaluate quality.

The trade-off is that characteristics are harder to evaluate automatically,
which is one reason the automated eval harness is deferred.
