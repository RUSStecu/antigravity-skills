---
name: gsd-core
description: "Get Shit Done (GSD Core): phase planning, verification, debugging, and milestone execution."
---

# gsd-core

Get Shit Done (GSD Core): phase planning, verification, debugging, and milestone execution.

This bundle contains **72** sub-skills. When a task matches one below, read its `SKILL.md` file with `read_file` before acting:

| Sub-skill | Description | File |
| :--- | :--- | :--- |
| `gsd-add-tests` | Generate tests for a completed phase based on UAT criteria and implementation | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-add-tests/SKILL.md` |
| `gsd-ai-integration-phase` | Generate an AI-SPEC.md design contract for phases that involve building AI systems. | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-ai-integration-phase/SKILL.md` |
| `gsd-audit-fix` | Autonomous audit-to-fix pipeline — find issues, classify, fix, test, commit | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-audit-fix/SKILL.md` |
| `gsd-audit-milestone` | Audit milestone completion against original intent before archiving | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-audit-milestone/SKILL.md` |
| `gsd-audit-uat` | Cross-phase audit of all outstanding UAT and verification items | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-audit-uat/SKILL.md` |
| `gsd-autonomous` | Run all remaining phases autonomously — discuss→plan→execute per phase | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-autonomous/SKILL.md` |
| `gsd-capture` | Capture ideas, tasks, notes, and seeds to their destination | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-capture/SKILL.md` |
| `gsd-cleanup` | Archive accumulated phase directories from completed milestones | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-cleanup/SKILL.md` |
| `gsd-code-review` | Review source files changed during a phase for bugs, security issues, and code quality problems | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-code-review/SKILL.md` |
| `gsd-complete-milestone` | Archive completed milestone and prepare for next version | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-complete-milestone/SKILL.md` |
| `gsd-config` | Configure GSD settings — workflow toggles, advanced knobs, integrations, and model profile | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-config/SKILL.md` |
| `gsd-debug` | Systematic debugging with persistent state across context resets | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-debug/SKILL.md` |
| `gsd-discuss-phase` | Gather phase context through adaptive questioning before planning. | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-discuss-phase/SKILL.md` |
| `gsd-docs-update` | Generate or update project documentation verified against the codebase | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-docs-update/SKILL.md` |
| `gsd-eval-review` | Audit an executed AI phase's evaluation coverage and produce an EVAL-REVIEW.md remediation plan. | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-eval-review/SKILL.md` |
| `gsd-execute-phase` | SDD phase execution — execute all plans in a phase with dependency-aware wave parallelization | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-execute-phase/SKILL.md` |
| `gsd-explore` | Socratic ideation and idea routing — think through ideas before committing to plans | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-explore/SKILL.md` |
| `gsd-extract-learnings` | Extract decisions, lessons, patterns, and surprises from completed phase artifacts | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-extract-learnings/SKILL.md` |
| `gsd-fast` | Execute a trivial task inline — no subagents, no planning overhead | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-fast/SKILL.md` |
| `gsd-forensics` | Post-mortem investigation for failed GSD workflows — diagnoses what went wrong. | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-forensics/SKILL.md` |
| `gsd-graphify` | Build, query, and inspect the project knowledge graph in .planning/graphs/ | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-graphify/SKILL.md` |
| `gsd-health` | Diagnose planning directory health and optionally repair issues | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-health/SKILL.md` |
| `gsd-help` | Show available GSD commands and usage guide | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-help/SKILL.md` |
| `gsd-import` | Ingest external plans with conflict detection against project decisions before writing anything. | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-import/SKILL.md` |
| `gsd-inbox` | Triage and review open GitHub issues and PRs against project templates and contribution guidelines. | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-inbox/SKILL.md` |
| `gsd-ingest-docs` | Bootstrap or merge a .planning/ setup from existing ADRs, PRDs, SPECs, and docs in a repo. | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-ingest-docs/SKILL.md` |
| `gsd-manager` | Interactive command center for managing multiple phases from one terminal | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-manager/SKILL.md` |
| `gsd-map-codebase` | Analyze codebase with parallel mapper agents to produce .planning/codebase/ documents | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-map-codebase/SKILL.md` |
| `gsd-mempalace-capture` | File a phase artifact into MemPalace; mirror decision facts into its temporal KG | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-mempalace-capture/SKILL.md` |
| `gsd-mempalace-recall` | Recall decisions, patterns, and surprises from MemPalace before planning | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-mempalace-recall/SKILL.md` |
| `gsd-milestone-summary` | Generate a comprehensive project summary from milestone artifacts for team onboarding and review | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-milestone-summary/SKILL.md` |
| `gsd-mvp-phase` | Plan a phase as a vertical MVP slice — user story, SPIDR splitting, then plan-phase | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-mvp-phase/SKILL.md` |
| `gsd-new-milestone` | Start a new milestone cycle — update PROJECT.md and route to requirements | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-new-milestone/SKILL.md` |
| `gsd-new-project` | Initialize a new project with deep context gathering and PROJECT.md | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-new-project/SKILL.md` |
| `gsd-next` | Smart entry — detect project state and route to the right next GSD action. | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-next/SKILL.md` |
| `gsd-ns-context` | codebase intel / map graphify docs learnings mempalace | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-ns-context/SKILL.md` |
| `gsd-ns-ideate` | exploration capture / explore sketch spike spec capture | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-ns-ideate/SKILL.md` |
| `gsd-ns-manage` | config workspace / workstreams thread update ship inbox | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-ns-manage/SKILL.md` |
| `gsd-ns-project` | project lifecycle / milestones audits summary | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-ns-project/SKILL.md` |
| `gsd-ns-review` | quality gates / code review debug audit security eval ui | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-ns-review/SKILL.md` |
| `gsd-ns-workflow` | workflow / discuss plan execute verify phase progress | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-ns-workflow/SKILL.md` |
| `gsd-onboard` | Guide existing codebase onboarding through mapping, doc ingest, and planning setup | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-onboard/SKILL.md` |
| `gsd-pause-work` | Create context handoff when pausing work mid-phase | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-pause-work/SKILL.md` |
| `gsd-phase` | Multi-phase management — add, insert, remove, or edit phases in ROADMAP.md (roadmap phase CRUD) | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-phase/SKILL.md` |
| `gsd-plan-phase` | Create detailed phase plan (PLAN.md) with verification loop | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-plan-phase/SKILL.md` |
| `gsd-plan-review-convergence` | Cross-AI plan convergence - replan until review concerns are resolved. | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-plan-review-convergence/SKILL.md` |
| `gsd-pr-branch` | Create a clean PR branch by filtering out .planning/ commits — ready for code review | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-pr-branch/SKILL.md` |
| `gsd-profile-user` | Generate developer behavioral profile and create Claude-discoverable artifacts | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-profile-user/SKILL.md` |
| `gsd-progress` | Check progress, advance workflow, or dispatch freeform intent — the unified GSD situational command | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-progress/SKILL.md` |
| `gsd-quick` | Execute a quick task with GSD guarantees (atomic commits, state tracking) but skip optional agents | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-quick/SKILL.md` |
| `gsd-quick-batch` | Batch several `/gsd-quick`-shaped tasks together — planned, dispatched, and merged as one run | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-quick-batch/SKILL.md` |
| `gsd-resume-work` | Resume work from previous session with full context restoration | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-resume-work/SKILL.md` |
| `gsd-review` | Request cross-AI peer review of phase plans from external AI CLIs | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-review/SKILL.md` |
| `gsd-review-backlog` | Review and promote backlog items to active milestone | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-review-backlog/SKILL.md` |
| `gsd-secure-phase` | Retroactively verify threat mitigations for a completed phase | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-secure-phase/SKILL.md` |
| `gsd-settings` | Configure GSD workflow toggles and model profile | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-settings/SKILL.md` |
| `gsd-ship` | Create PR, run review, and prepare for merge after verification passes | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-ship/SKILL.md` |
| `gsd-sketch` | Sketch UI/design ideas with throwaway HTML mockups, or propose what to sketch next (frontier mode) | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-sketch/SKILL.md` |
| `gsd-spec-phase` | Clarify WHAT a phase delivers with ambiguity scoring; produces a SPEC.md before discuss-phase. | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-spec-phase/SKILL.md` |
| `gsd-spike` | Spike an idea through experiential exploration, or propose what to spike next (frontier mode) | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-spike/SKILL.md` |
| `gsd-stats` | Display project statistics — phases, plans, requirements, git metrics, and timeline | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-stats/SKILL.md` |
| `gsd-surface` | Toggle which skills are surfaced — apply a profile, list, or disable a cluster without reinstall | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-surface/SKILL.md` |
| `gsd-thread` | Manage persistent context threads for cross-session work | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-thread/SKILL.md` |
| `gsd-ui-phase` | Generate UI design contract (UI-SPEC.md) for frontend phases | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-ui-phase/SKILL.md` |
| `gsd-ui-review` | Retroactive 6-pillar visual audit of implemented frontend code | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-ui-review/SKILL.md` |
| `gsd-ultraplan-phase` | [BETA] Offload plan phase to Claude Code's ultraplan cloud; review in browser and import back. | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-ultraplan-phase/SKILL.md` |
| `gsd-undo` | Safe git revert. Roll back phase or plan commits using the phase manifest with dependency checks. | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-undo/SKILL.md` |
| `gsd-update` | Update GSD to latest version with changelog display | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-update/SKILL.md` |
| `gsd-validate-phase` | Retroactively audit and fill Nyquist validation gaps for a completed phase | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-validate-phase/SKILL.md` |
| `gsd-verify-work` | Validate built features through conversational UAT | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-verify-work/SKILL.md` |
| `gsd-workspace` | Manage GSD workspaces — create, list, or remove isolated workspace environments | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-workspace/SKILL.md` |
| `gsd-workstreams` | Manage parallel workstreams — list, create, switch, status, progress, complete, and resume | `~/.gemini/config/plugins/tim-ngoding/skills/gsd-core/subskills/gsd-workstreams/SKILL.md` |
