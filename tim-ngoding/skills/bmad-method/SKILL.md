---
name: bmad-method
description: "Breakthrough Method for Agile AI-Driven Development (roles, specs, architecture, QA)."
---

# bmad-method

Breakthrough Method for Agile AI-Driven Development (roles, specs, architecture, QA).

This bundle contains **57** sub-skills. When a task matches one below, read its `SKILL.md` file with `read_file` before acting:

| Sub-skill | Description | File |
| :--- | :--- | :--- |
| `acme-arch-review` | Reviews Acme service designs against PostgreSQL 16 RLS, Kafka transactional outbox, and EU data residency rules. Use ... | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/acme-arch-review/SKILL.md` |
| `bmad` | BMad advisor, router, and installation manager across all installed modules. Use when the user addresses BMad directl... | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/bmad/SKILL.md` |
| `bmad-advanced-elicitation` | Pushes a draft off its first answer with critique methods and proposes one revision. Use when the user or another ski... | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/bmad-advanced-elicitation/SKILL.md` |
| `bmad-agent-analyst` | Mary, the Business Analyst. Use when the user asks for Mary, the analyst or the business analyst, wants market or com... | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/bmad-agent-analyst/SKILL.md` |
| `bmad-agent-architect` | Winston, the System Architect. Use when the user asks for Winston or the architect, or wants architecture coaching or... | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/bmad-agent-architect/SKILL.md` |
| `bmad-agent-dev` | Amelia, the developer: gets a change built, reviewed and accepted with the development skills. Use when the user asks... | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/bmad-agent-dev/SKILL.md` |
| `bmad-agent-pm` | John, the Product Manager. Use when the user asks for John, the PM or the product manager, or wants product coaching,... | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/bmad-agent-pm/SKILL.md` |
| `bmad-agent-po` | Sofia, the Product Owner: turns any input (an idea, brief, PRD, transcript, notes) into a program, initiative, or epi... | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/bmad-agent-po/SKILL.md` |
| `bmad-agent-ux-designer` | Sally, the UX Designer. Use when the user asks for Sally or the UX designer, wants to start UX-first with user psycho... | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/bmad-agent-ux-designer/SKILL.md` |
| `bmad-brainstorming` | Facilitate a brainstorming session using diverse creative techniques. Use when the user says 'help me brainstorm' or ... | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/bmad-brainstorming/SKILL.md` |
| `bmad-build` | Implements a story, feature, or bug fix end to end: plan, code, review, verify. Use when the user hands one over and ... | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/bmad-build/SKILL.md` |
| `bmad-build-auto` | Implements one story, feature, or bug fix end to end without human interaction: plan, code, review, verify, report st... | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/bmad-build-auto/SKILL.md` |
| `bmad-code-review` | Review code changes with several independent reviewers in parallel, then triage and present the findings. Use when th... | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/bmad-code-review/SKILL.md` |
| `bmad-creative-agent-director` | Clio, the Creative Director. Use when the user asks for Clio or the creative director, or wants help with creative wo... | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/bmad-creative-agent-director/SKILL.md` |
| `bmad-customize` | Authors and edits customization overrides, cross-skill rules, central and module settings, and facilitation templates... | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/bmad-customize/SKILL.md` |
| `bmad-deep-recon` | Decision-grade research on a topic or this repository. Use when the user says "deep recon", "research this", "draft a... | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/bmad-deep-recon/SKILL.md` |
| `bmad-eval` | Runs the evals of a BMad skill through the agent harness the user works in and reports what they show: baseline again... | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/bmad-eval/SKILL.md` |
| `bmad-facilitate` | Adaptive coaching engine for creating, updating, or validating structured deliverables and visual artifacts from faci... | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/bmad-facilitate/SKILL.md` |
| `bmad-forge-idea` | Test a half-formed idea in a questioning conversation, with different personas probing its weak points, until the use... | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/bmad-forge-idea/SKILL.md` |
| `bmad-founder-agent-advisor` | Nadia, the Founder Advisor. Use when the user asks for Nadia, the founder advisor, the startup advisor or the advisor... | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/bmad-founder-agent-advisor/SKILL.md` |
| `bmad-ingest` | Turns a transcript, thread, voice memo or long document into a cited note agents can act on. Use when the user says "... | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/bmad-ingest/SKILL.md` |
| `bmad-party-mode` | Orchestrates lively group discussions between installed BMAD agents or custom personas, and helps author custom parti... | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/bmad-party-mode/SKILL.md` |
| `bmad-project-context` | Set up, adopt, refresh, or audit a repository''s agent instructions (the AGENTS.md block) so AI agents work well in t... | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/bmad-project-context/SKILL.md` |
| `bmad-qa-generate-e2e-tests` | Add end-to-end and API tests for features that already work, following the project''s existing test harness. Use when... | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/bmad-qa-generate-e2e-tests/SKILL.md` |
| `bmad-retrospective` | Review a finished epic folder in the ticket tree against the evidence it left behind — the epic file, each ticket''s ... | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/bmad-retrospective/SKILL.md` |
| `bmad-review` | Runs one or more installed review lenses — adversarial critique, edge cases, verification gaps, structure, prose — an... | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/bmad-review/SKILL.md` |
| `bmad-shard-pro` | Makes long documents easy for agents to navigate. Use when the user says "shard this document", "this file is too lon... | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/bmad-shard-pro/SKILL.md` |
| `bmad-toolsmith` | Smithy the Toolsmith builds and maintains BMad skills, agents and modules. Use when the user asks for Smithy or says ... | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/bmad-toolsmith/SKILL.md` |
| `bmad-walkthrough` | Guide a human review of a commit, PR, file, or directory. Use when invoked by name | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/bmad-walkthrough/SKILL.md` |
| `bmod-acme` | Acme Corp internal engineering, UX, and compliance standards module. | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/bmod-acme/SKILL.md` |
| `bmod-core-tools` | Required bmod metadata. Never invoke this skill. | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/bmod-core-tools/SKILL.md` |
| `bmod-legacysec` | Legacy security scanner module stub. Ask bmad to run `bmad setup legacysec`. | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/bmod-legacysec/SKILL.md` |
| `bmod-m10` | Module m10 stub. Ask bmad to run `bmad setup m10`. | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/bmod-m10/SKILL.md` |
| `bmod-m6` | Module m6 stub. Ask bmad to run `bmad setup m6`. | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/bmod-m6/SKILL.md` |
| `bmod-m7` | Module m7 stub. Ask bmad to run `bmad setup m7`. | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/bmod-m7/SKILL.md` |
| `bmod-m8` | Module m8 stub. Ask bmad to run `bmad setup m8`. | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/bmod-m8/SKILL.md` |
| `bmod-m9` | Module m9 stub. Ask bmad to run `bmad setup m9`. | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/bmod-m9/SKILL.md` |
| `bmod-method` | Required bmod metadata. Never invoke this skill. | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/bmod-method/SKILL.md` |
| `bmod-sample` | Required bmod metadata. Never invoke this skill. | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/bmod-sample/SKILL.md` |
| `bmod-sec` | Security review module stub. Ask bmad to run `bmad setup sec`. | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/bmod-sec/SKILL.md` |
| `bmod-toolsmith` | Required bmod metadata. Never invoke this skill. | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/bmod-toolsmith/SKILL.md` |
| `deprecated-shim` | DEPRECATED — consolidated into bmad-foo; this skill will be removed in v7 in favor of `bmad-foo`. | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/deprecated-shim/SKILL.md` |
| `legacy-scan` | Scans container images and SBOMs for vulnerabilities. | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/legacy-scan/SKILL.md` |
| `m10-audit` | Audits m10 configs. Use for m10. | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/m10-audit/SKILL.md` |
| `m10-report` | Exports m10 summary. Use for m10. | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/m10-report/SKILL.md` |
| `m6-audit` | Audits m6 configs. Use for m6. | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/m6-audit/SKILL.md` |
| `m6-report` | Exports m6 summary. Use for m6. | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/m6-report/SKILL.md` |
| `m7-audit` | Audits m7 configs. Use for m7. | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/m7-audit/SKILL.md` |
| `m7-report` | Exports m7 summary. Use for m7. | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/m7-report/SKILL.md` |
| `m8-audit` | Audits m8 configs. Use for m8. | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/m8-audit/SKILL.md` |
| `m8-report` | Exports m8 summary. Use for m8. | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/m8-report/SKILL.md` |
| `m9-audit` | Audits m9 configs. Use for m9. | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/m9-audit/SKILL.md` |
| `m9-report` | Exports m9 summary. Use for m9. | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/m9-report/SKILL.md` |
| `missing-trigger` | Generates a thing and writes it to disk for the user. | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/missing-trigger/SKILL.md` |
| `sample-skill` | Writes an architecture decision record (ADR). Use when the user says "record this decision", "write an ADR" or "we de... | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/sample-skill/SKILL.md` |
| `sec-threat-model` | Builds threat models for sensitive features. Use when asked to threat model auth, payments, or PII. | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/sec-threat-model/SKILL.md` |
| `with-trigger` | Generates a thing and writes it to disk. Use when the user asks to scaffold a thing. | `~/.gemini/config/plugins/tim-ngoding/skills/bmad-method/subskills/with-trigger/SKILL.md` |
