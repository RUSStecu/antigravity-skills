---
name: claude-mem
description: "Pola memori persisten & pencarian konteks lintas sesi."
---

# claude-mem

Pola memori persisten & pencarian konteks lintas sesi.

This bundle contains **37** sub-skills. When a task matches one below, read its `SKILL.md` file with `read_file` before acting:

| Sub-skill | Description | File |
| :--- | :--- | :--- |
| `agent-cost-report` | Believable agent cost report for any period, default the last 7 full days PT, not counting today. Measured tokens fro... | `~/.gemini/config/plugins/tim-kantor/skills/claude-mem/subskills/agent-cost-report/SKILL.md` |
| `babysit` | Watch a pull request or review cycle until it is ready to merge. Use when asked to babysit, monitor, or keep checking... | `~/.gemini/config/plugins/tim-kantor/skills/claude-mem/subskills/babysit/SKILL.md` |
| `backup-setup` | Set up, check, or restore local claude-mem database snapshots. Use when the user says "set up backups", "back up my m... | `~/.gemini/config/plugins/tim-kantor/skills/claude-mem/subskills/backup-setup/SKILL.md` |
| `build` | Fully automate a coding task with make-plan, do, and babysit. | `~/.gemini/config/plugins/tim-kantor/skills/claude-mem/subskills/build/SKILL.md` |
| `build-and-release` | Fully automate building and releasing a coding task. | `~/.gemini/config/plugins/tim-kantor/skills/claude-mem/subskills/build-and-release/SKILL.md` |
| `ccs-align` | Run the CCS Align seat's hourly breathing cycle — prove the local claude-mem worker is healthy, pull needle observati... | `~/.gemini/config/plugins/tim-kantor/skills/claude-mem/subskills/ccs-align/SKILL.md` |
| `childhood` | Babysit a shipped release after merge, publication, or deployment. Verify published packages, production behavior, in... | `~/.gemini/config/plugins/tim-kantor/skills/claude-mem/subskills/childhood/SKILL.md` |
| `cloud-sync` | Set up or check claude-mem cloud sync with cmem.ai Pro. Use when the user says "set up cloud sync", "sync my memories... | `~/.gemini/config/plugins/tim-kantor/skills/claude-mem/subskills/cloud-sync/SKILL.md` |
| `community-sweep` | Land community pull requests as the contributor and answer community issues on thedotmack/claude-mem. Takes stock of ... | `~/.gemini/config/plugins/tim-kantor/skills/claude-mem/subskills/community-sweep/SKILL.md` |
| `dashboard-chat-best-practices` | Apply dashboard-grade chat UX patterns in the Eve chat template. Use when changing Next.js Cache Components/PPR behav... | `~/.gemini/config/plugins/tim-kantor/skills/claude-mem/subskills/dashboard-chat-best-practices/SKILL.md` |
| `design-is` | Audit a design against Dieter Rams' ten "Good design is..." principles, then hand off a /make-plan prompt for one of ... | `~/.gemini/config/plugins/tim-kantor/skills/claude-mem/subskills/design-is/SKILL.md` |
| `do` | Execute a phased implementation plan using subagents. Use when asked to execute, run, or carry out a plan — especiall... | `~/.gemini/config/plugins/tim-kantor/skills/claude-mem/subskills/do/SKILL.md` |
| `eve-chat-template-eve` | Work safely on Eve-specific internals in the Eve chat template. Use when changing the Eve agent, withEve routes, eveC... | `~/.gemini/config/plugins/tim-kantor/skills/claude-mem/subskills/eve-chat-template-eve/SKILL.md` |
| `handoff` | Generate a HANDOFF.md that captures goal, current state, files touched, failed attempts, and next steps — so a fresh ... | `~/.gemini/config/plugins/tim-kantor/skills/claude-mem/subskills/handoff/SKILL.md` |
| `host-observer` | Use this when fulfilling claude-mem observer jobs on Grok Bot: reply only skip_summary or one full observation XML, n... | `~/.gemini/config/plugins/tim-kantor/skills/claude-mem/subskills/host-observer/SKILL.md` |
| `how-it-works` | Explain how claude-mem captures observations, when memory injection kicks in, and where data lives. Use when the user... | `~/.gemini/config/plugins/tim-kantor/skills/claude-mem/subskills/how-it-works/SKILL.md` |
| `install` | Use this when setting up claude-mem on Cursor: local or remote worker, local host-login observer or remote cmem.ai in... | `~/.gemini/config/plugins/tim-kantor/skills/claude-mem/subskills/install/SKILL.md` |
| `knowledge-agent` | Build and query AI-powered knowledge bases from claude-mem observations. Use when users want to create focused "brain... | `~/.gemini/config/plugins/tim-kantor/skills/claude-mem/subskills/knowledge-agent/SKILL.md` |
| `learn-codebase` | Prime a codebase by reading every source file in full. Use when starting work on a new or unfamiliar project, or when... | `~/.gemini/config/plugins/tim-kantor/skills/claude-mem/subskills/learn-codebase/SKILL.md` |
| `make-plan` | Create a detailed, phased implementation plan with documentation discovery. Use when asked to plan a feature, task, o... | `~/.gemini/config/plugins/tim-kantor/skills/claude-mem/subskills/make-plan/SKILL.md` |
| `mem-search` | This skill should be used when the user asks to "search memory", "what do you remember about X", "check claude-mem", ... | `~/.gemini/config/plugins/tim-kantor/skills/claude-mem/subskills/mem-search/SKILL.md` |
| `mem-setup` | This skill should be used when the user asks to "set up claude-mem", "pair claude-mem", "connect cmem", "add my cmem ... | `~/.gemini/config/plugins/tim-kantor/skills/claude-mem/subskills/mem-setup/SKILL.md` |
| `mode-creator` | Interactively create, install, activate, and verify custom claude-mem modes, including domain-specific observation ty... | `~/.gemini/config/plugins/tim-kantor/skills/claude-mem/subskills/mode-creator/SKILL.md` |
| `oh-my-issues` | Cluster a GitHub issue backlog by root cause into a small set of plan-master issues, redirect children with a standar... | `~/.gemini/config/plugins/tim-kantor/skills/claude-mem/subskills/oh-my-issues/SKILL.md` |
| `openclaw` | - | `~/.gemini/config/plugins/tim-kantor/skills/claude-mem/subskills/openclaw/SKILL.md` |
| `owner-goals` | Map what the owner wants from the prompts they typed themselves (prompts an agent wrote are left out), then sort it i... | `~/.gemini/config/plugins/tim-kantor/skills/claude-mem/subskills/owner-goals/SKILL.md` |
| `pathfinder` | Map a codebase into feature-grouped flowcharts, identify duplicated concerns across features, and propose a unified a... | `~/.gemini/config/plugins/tim-kantor/skills/claude-mem/subskills/pathfinder/SKILL.md` |
| `release` | Fully automate a release with version-bump and childhood. | `~/.gemini/config/plugins/tim-kantor/skills/claude-mem/subskills/release/SKILL.md` |
| `request-progress` | Group recent conversations into overall requests, review each one's progress from memory, sort each into one of the o... | `~/.gemini/config/plugins/tim-kantor/skills/claude-mem/subskills/request-progress/SKILL.md` |
| `screenpipe` | Search screen and audio history recorded by Screenpipe and optionally save selected context into claude-mem. Use when... | `~/.gemini/config/plugins/tim-kantor/skills/claude-mem/subskills/screenpipe/SKILL.md` |
| `smart-explore` | Token-optimized structural code search using tree-sitter AST parsing. Use instead of reading full files when you need... | `~/.gemini/config/plugins/tim-kantor/skills/claude-mem/subskills/smart-explore/SKILL.md` |
| `standup` | Facilitate a read-only standup across git worktrees, branches, or PRs to compare changes and produce one consolidatio... | `~/.gemini/config/plugins/tim-kantor/skills/claude-mem/subskills/standup/SKILL.md` |
| `timeline-report` | Generate a "Journey Into [Project]" narrative report analyzing a project's entire development history from claude-mem... | `~/.gemini/config/plugins/tim-kantor/skills/claude-mem/subskills/timeline-report/SKILL.md` |
| `version-bump` | Maintainer release workflow for the thedotmack/claude-mem repository only. Handles version increments across package.... | `~/.gemini/config/plugins/tim-kantor/skills/claude-mem/subskills/version-bump/SKILL.md` |
| `weekly-digests` | Generate a serial week-by-week narrative digest of a project's full claude-mem timeline. Splits the timeline into per... | `~/.gemini/config/plugins/tim-kantor/skills/claude-mem/subskills/weekly-digests/SKILL.md` |
| `what-the` | What the? Use when the user wants a plain-English breakdown of something technical — the who, what, where, why, and w... | `~/.gemini/config/plugins/tim-kantor/skills/claude-mem/subskills/what-the/SKILL.md` |
| `wowerpoint` | Turn one document into a kawaii NotebookLM slide deck. Use for "wowerpoint this", "make a deck about <file>", "turn t... | `~/.gemini/config/plugins/tim-kantor/skills/claude-mem/subskills/wowerpoint/SKILL.md` |
