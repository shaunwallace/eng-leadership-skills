# Contributing

Thanks for considering a contribution. This repo is for skills grounded in
real engineering leadership practice, so the bar is: have you actually done
the thing the skill helps with?

## Adding a new skill

1. Fork the repo and create a branch
2. Create a folder under `skills/` with a descriptive kebab-case name
3. Include all of the following:
   - `SKILL.md` — Skill definition with YAML frontmatter
   - `CHANGELOG.md` — Version history, starting at 0.1.0
   - `tests/` — At least one test case (see Testing below)
4. Optionally include:
   - `references/` — Examples, templates, supporting material
5. Open a PR using the pull request template

## Testing

Every skill needs at least one test case in its `tests/` directory. A test
case is a markdown file that contains:

1. **Scenario** — A brief description of what's being tested
2. **Sample Input** — A realistic prompt that a user would give
3. **Expected Output Characteristics** — Not a verbatim expected output,
   but a description of what good output looks like and what it should NOT
   contain

Test cases serve two purposes: they show new users what the skill produces,
and they let contributors verify that changes haven't broken existing
behaviour.

Good test cases cover edge cases and difficult situations, not just the
happy path. For example, a performance review skill should have a test
case for a borderline rating, not just a straightforward "exceeds
expectations" scenario.

To validate a skill against its tests, run the sample input through Claude
with the SKILL.md loaded and check the output against the expected
characteristics. This is a manual process for now.

## Skill quality checklist

Before submitting a PR, verify:

- [ ] The YAML `description` includes concrete trigger phrases that a user
  would actually type, not just abstract categories
- [ ] The skill encodes a specific point of view, not generic advice
- [ ] Instructions are actionable — someone could follow them without
  additional context
- [ ] Output formats are well-defined with clear structure
- [ ] Limitations and boundaries are flagged (especially for sensitive areas
  like PIPs, legal matters, or personnel decisions)
- [ ] At least one test case exists with a realistic scenario
- [ ] No company-specific or personally identifying information is included

## Improving an existing skill

Found an edge case? Got a better framing? Open a PR with:

- What scenario exposed the gap
- Your proposed change
- How you tested it
- An update to CHANGELOG.md describing the change

If the change is substantive (not just a typo), add a test case that
demonstrates the improvement.

## Style

- Write in plain English. No jargon for jargon's sake.
- Be opinionated. "It depends" is rarely a useful skill instruction.
- Be honest about limitations. Flag where human judgment is essential.
- Keep it tight. Skills should be as long as they need to be and no longer.
- Use concrete examples. Abstract advice is hard to follow and harder to test.
