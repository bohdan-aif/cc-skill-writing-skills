# Writing Skills

> A Claude Code skill for creating, testing, and deploying Claude Code skills using Test-Driven Development

## What This Does

Applies TDD methodology to skill authoring. Write test cases (pressure scenarios with subagents), watch them fail (baseline behavior), write the skill (documentation), watch tests pass (agents comply), and refactor (close loopholes).

Includes comprehensive guidance on:
- Skill structure and YAML frontmatter
- Claude Search Optimization (CSO) for discoverability
- Flowchart usage and graphviz conventions
- Bulletproofing skills against agent rationalization
- Testing with subagents

## Installation

```bash
git clone https://github.com/bohdan-aif/cc-skill-writing-skills.git ~/.claude/skills/writing-skills
```

Then invoke with `/writing-skills` in Claude Code.

## Files

| File | Purpose |
|------|---------|
| `SKILL.md` | Main skill reference — TDD for skills |
| `anthropic-best-practices.md` | Official Anthropic skill authoring guidance |
| `testing-skills-with-subagents.md` | Complete testing methodology |
| `persuasion-principles.md` | Research on making skills persuasive |
| `graphviz-conventions.dot` | Style rules for flowcharts |
| `render-graphs.js` | Render skill flowcharts to SVG |

## Required API Keys

None.

## License

MIT
