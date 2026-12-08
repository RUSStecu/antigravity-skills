---
name: agentskills-spec
description: "Reference specification for writing portable SKILL.md files (agentskills.io specification)."
---

# Agent Skills Specification

Reference: https://agentskills.io/specification

## Required Structure
Each skill lives in a directory `<skill-name>/` containing `SKILL.md` with YAML frontmatter:
- `name`: lowercase kebab-case matching the directory name
- `description`: concise explanation of what the skill does and when to activate it

Optional subdirectories: `scripts/`, `references/`, `assets/`.
