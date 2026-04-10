# Engineering Leadership Skills

A library of AI-augmented skills for engineering leaders. Each skill is a structured prompt designed for use as a Claude runtime skill, but readable and adaptable enough to use with any AI assistant.

![Description of the image](./assets/Gemini_Generated_Image_qxk90fqxk90fqxk9.png)

## What this is

Engineering leadership (or leadership of all kinds) involves a lot of structured thinking and writing — performance reviews, org design, stakeholder communications, hiring decisions, coaching conversations. Most of this work follows patterns that benefit from consistency, but the patterns live in people's heads rather than in reusable tools.

This repo captures those patterns as skills: documented, version-controlled, and designed to work with AI assistants (particularly Claude) to produce better outputs faster.

## What this isn't

These skills are starting points, not finished products. They provide structure, quality criteria, and a point of view, but they won't produce good output on their own.

The work of engineering leadership is deeply contextual. Your company culture, your team's history, the trust you've built with a specific person, the way your organisation talks about hard things. None of that lives in a SKILL.md file. It lives in your head, and you need to bring it for these to have any real value.

A skill can remind you to include stability anchors in a reorg announcement. It can't know that your team has been through three reorgs in eighteen months and the tone needs to reflect that. A skill can push you to add a second growth area to a performance review. It can't know that this person is going through a difficult period and the conversation needs to be handled with care.

Use these as scaffolding. Layer in your own context, your own tone of voice, and your own judgment about what this specific situation requires. Fork them. Change them. Disagree with them. The skills are opinionated because opinions are useful starting points, but your lived experience of leading your team matters more than anything written here.

## How to use these skills

### As Claude runtime skills

Each skill folder contains a `SKILL.md` file that follows the Claude skills format. There are two ways to install them depending on how you use Claude.

**Claude.ai (Projects)**

1. Create a new Project (or open an existing one)
2. In the Project's knowledge section, upload the `SKILL.md` file from the skill you want to use
3. If the skill has a `references/` folder, upload those files too
4. Claude will follow the skill's instructions when your request matches its trigger description

**Claude Code / Custom environments**

1. Clone this repo: `git clone https://github.com/YOUR_USERNAME/eng-leadership-skills.git`
2. Copy the skill folders you want into your skills directory (typically `/mnt/skills/user/`)
3. Claude will automatically detect and use the skill when your request matches its trigger description

To stay up to date, pull from the repo periodically. If you've forked and customised skills, manage updates the same way you'd handle any upstream merge.

### Without Claude

Each `SKILL.md` is a plain markdown file. If you use a different AI assistant, you can read the skill's instructions and adapt them into your own prompts. The workflow steps, output formats, and quality criteria are all transferable — they're not locked to Claude's runtime format.

## What it looks like

You ask Claude to help with a performance review. With the skill loaded, instead of getting generic advice, Claude asks for the right inputs, pushes back when your evidence is vague, and produces a review calibrated to the person's level.

**Your input:**
> Write a performance review for Alex, a Senior Engineer, covering H2.
> They led the auth service migration (incidents dropped from 3/month to zero),
> mentored two junior engineers through their first production deployments,
> and fixed a connection pool leak nobody else could reproduce. Growth area:
> tends to solve problems solo rather than pulling in other teams early.

**What the skill does differently than a generic prompt:**
- Pushes you on whether one growth area is realistic or whether you're avoiding harder feedback
- Frames the growth area as a level-appropriate challenge ("ready to start influencing technical direction beyond their immediate team") rather than a deficiency
- Calibrates the assessment to senior engineer expectations, not generic praise
- Connects each accomplishment to impact, not just activity
- Gives a clear, unhedged rating recommendation

Each skill encodes this kind of domain-specific judgment. See the `tests/` directory in any skill for more detailed input/output examples.

## Skills

| Skill | Description |
|-------|-------------|
| [Performance & Feedback](./skills/performance-feedback/) | Reviews, calibration, feedback conversations, PIPs |
| [Team Communications](./skills/team-comms/) | Announcements, departure messages, org changes, sensitive comms |
| [Critical Analysis](./skills/critical-analysis/) | Steel man synthesis, proposal assessment, comparative analysis |
| [Incident Post-Mortems](./skills/incident-post-mortems/) | Blameless post-mortems, incident comms, learning reviews, action item quality |
| [Strategy Crafting](./skills/strategy-crafting/) | Diagnosis, guiding policy, coherent actions — with challenge and pressure-testing |
| [Technical Strategy & Vision](./skills/technical-strategy-vision/) | Technical vision, technical strategy, architecture principles, alignment reviews |

Additional skills are planned for org design, 1:1s and coaching, hiring, and stakeholder management. See [ROADMAP.md](./ROADMAP.md) for details and priority order.

## Skill anatomy

Each skill follows a consistent structure:

```
skills/
  skill-name/
    SKILL.md          # Skill definition (instructions, workflow, quality criteria)
    tests/            # Sample inputs and expected outputs for validation
    references/       # Examples, templates, supporting material (optional)
    CHANGELOG.md      # Version history
```

### SKILL.md format

Every `SKILL.md` starts with a YAML frontmatter block:

```yaml
---
name: skill-name
description: >
  A clear description of what this skill does, when to trigger it,
  and example phrases that should activate it. This block is what
  Claude uses to decide whether to load the skill.
---
```

The body contains the full instructions: workflow steps, output format, tone guidance, and quality criteria.

The `description` field is a routing rule — it determines when Claude activates the skill. A bad description means the skill either never fires or fires for the wrong requests. When writing descriptions, include concrete trigger phrases that a user would actually type, not abstract categories.

### tests/ directory

Each complete skill includes a `tests/` directory with sample scenarios that demonstrate expected behaviour. These serve two purposes: they show new users what the skill produces, and they let contributors verify that changes haven't broken existing behaviour.

Each test is a markdown file containing a sample input and the kind of output the skill should produce. See any complete skill's `tests/` directory for the format.

## Design principles

**Opinionated but adaptable.** Each skill encodes a specific point of view on how to do the work well. That opinion comes from real leadership experience, not generic best practices. But every skill is designed to be forked and adapted.

**Context over templates.** Skills provide enough context that AI can make good judgments, rather than rigid fill-in-the-blank templates. The goal is to capture the thinking behind good leadership writing, not just the formatting.

**Honest about limitations.** Skills flag where human judgment is essential and where AI assistance has clear boundaries — particularly around sensitive personnel decisions, legal implications, and cultural context.

**Built for iteration.** Skills improve through use. The CHANGELOG tracks how each skill evolves as it encounters real-world edge cases.

## Versioning

This repo uses [semantic versioning](https://semver.org/). Releases are tagged at the repo level.

- **Patch** (0.1.x): Typo fixes, minor wording improvements, additional test cases
- **Minor** (0.x.0): New skills added, significant improvements to existing skills
- **Major** (x.0.0): Breaking changes to SKILL.md format, YAML frontmatter schema changes, structural reorganisation

Each skill also has its own `CHANGELOG.md` tracking what changed and why.

Pin to a specific release tag if you need stability. Pull from `main` if you want the latest.

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for the full guide. The short version:

1. Fork the repo
2. Create a skill folder following the anatomy above
3. Include `SKILL.md`, `CHANGELOG.md`, and at least one test case in `tests/`
4. Open a PR using the pull request template

Quality bar: skills should be grounded in actual leadership practice, not theoretical frameworks you read about once. If you haven't done the thing the skill helps with, it probably isn't ready yet.

## Roadmap

See [ROADMAP.md](./ROADMAP.md) for what's planned, what's deferred, and the reasoning behind key design decisions.

## License

MIT — use these however you want. Attribution appreciated but not required.
