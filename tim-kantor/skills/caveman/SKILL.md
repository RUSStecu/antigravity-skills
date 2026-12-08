---
name: caveman
description: "Komunikasi super singkat, padat, to-the-point, dan hemat token."
---

# caveman

Komunikasi super singkat, padat, to-the-point, dan hemat token.

This bundle contains **22** sub-skills. When a task matches one below, read its `SKILL.md` file with `read_file` before acting:

| Sub-skill | Description | File |
| :--- | :--- | :--- |
| `cavecrew` | When to delegate to `cavecrew-investigator` (locate code), `cavecrew-builder` (1-2 file edit) or `cavecrew-reviewer` ... | `~/.gemini/config/plugins/tim-kantor/skills/caveman/subskills/cavecrew/SKILL.md` |
| `caveman` | Terse caveman voice: answer first, fluff gone, every technical fact kept. Use for /caveman, "caveman mode", "talk lik... | `~/.gemini/config/plugins/tim-kantor/skills/caveman/subskills/caveman/SKILL.md` |
| `caveman-commit` | Write a Conventional Commits message compressed to intent only. Use for "write a commit", "commit message", /commit o... | `~/.gemini/config/plugins/tim-kantor/skills/caveman/subskills/caveman-commit/SKILL.md` |
| `caveman-compress` | Compress a memory file such as CLAUDE.md or a todo list into caveman format to save input tokens, keeping a readable ... | `~/.gemini/config/plugins/tim-kantor/skills/caveman/subskills/caveman-compress/SKILL.md` |
| `caveman-discover` | Find and label every LLM workflow in the repository so Caveman Cloud groups spend by workflow instead of one bucket. ... | `~/.gemini/config/plugins/tim-kantor/skills/caveman/subskills/caveman-discover/SKILL.md` |
| `caveman-evidence-review` | Read-only review of Caveman Cloud evidence: cost, Cave Score, workflows, traces, latency, errors, routing, savings. U... | `~/.gemini/config/plugins/tim-kantor/skills/caveman/subskills/caveman-evidence-review/SKILL.md` |
| `caveman-explore` | Read-only repository explorer for cold-start orientation, broad cross-file localization, or when a direct search fail... | `~/.gemini/config/plugins/tim-kantor/skills/caveman/subskills/caveman-explore/SKILL.md` |
| `caveman-help` | Quick-reference card for the three caveman skills and their commands. Trigger: /caveman-help or "caveman help". | `~/.gemini/config/plugins/tim-kantor/skills/caveman/subskills/caveman-help/SKILL.md` |
| `caveman-learn` | Act on a Caveman learn report - review the ranked token sinks, apply cost-lowering fixes with per-edit consent, and r... | `~/.gemini/config/plugins/tim-kantor/skills/caveman/subskills/caveman-learn/SKILL.md` |
| `caveman-manage` | Inspect Caveman Cloud's experiment lifecycle and block unsafe execution. Use when asked to start, approve, cancel, pr... | `~/.gemini/config/plugins/tim-kantor/skills/caveman/subskills/caveman-manage/SKILL.md` |
| `caveman-optimize` | Turn a Caveman optimization observation into an operator-chosen candidate with a paired baseline evaluation. Use when... | `~/.gemini/config/plugins/tim-kantor/skills/caveman/subskills/caveman-optimize/SKILL.md` |
| `caveman-review` | Compressed code review - one line per finding with location, problem and fix. Use for /caveman-review, "review this P... | `~/.gemini/config/plugins/tim-kantor/skills/caveman/subskills/caveman-review/SKILL.md` |
| `caveman-setup` | Wire a repository through the Caveman Cloud gateway so every LLM request is measured, with no behavior change. Use fo... | `~/.gemini/config/plugins/tim-kantor/skills/caveman/subskills/caveman-setup/SKILL.md` |
| `caveman-stats` | Show recorded output and cache-read token usage and mode attribution for the current Claude Code session, or locate t... | `~/.gemini/config/plugins/tim-kantor/skills/caveman/subskills/caveman-stats/SKILL.md` |
| `investigate-first` | Diagnose ambiguous failures before editing. Use for unknown causes, intermittent behavior, performance regressions, o... | `~/.gemini/config/plugins/tim-kantor/skills/caveman/subskills/investigate-first/SKILL.md` |
| `lean-build` | Build feature work with high overbuilding risk. Use for new behavior, product slices, or integrations where repositor... | `~/.gemini/config/plugins/tim-kantor/skills/caveman/subskills/lean-build/SKILL.md` |
| `megacave` | Caveman in Classical Chinese: 文言文 register, far fewer characters, technical terms verbatim. Invoke only with /megacav... | `~/.gemini/config/plugins/tim-kantor/skills/caveman/subskills/megacave/SKILL.md` |
| `migration` | Implement reversible compatibility-safe transitions. Use for schema, data, API, protocol, configuration, or dependenc... | `~/.gemini/config/plugins/tim-kantor/skills/caveman/subskills/migration/SKILL.md` |
| `safe-refactor` | Restructure code while preserving behavior. Use for extraction, consolidation, ownership moves, or cleanup where veri... | `~/.gemini/config/plugins/tim-kantor/skills/caveman/subskills/safe-refactor/SKILL.md` |
| `surgical-patch` | Fix bugs and small behavior changes at the narrowest responsible layer. Use when regression proof, preserved surround... | `~/.gemini/config/plugins/tim-kantor/skills/caveman/subskills/surgical-patch/SKILL.md` |
| `ultracave` | Caveman at maximum compression: fragments, one word when one word is enough, each fact once. Invoke only with /ultrac... | `~/.gemini/config/plugins/tim-kantor/skills/caveman/subskills/ultracave/SKILL.md` |
| `verify-and-stop` | Prove existing work meets acceptance conditions without expanding scope. Use for validation-only tasks, completion ch... | `~/.gemini/config/plugins/tim-kantor/skills/caveman/subskills/verify-and-stop/SKILL.md` |
