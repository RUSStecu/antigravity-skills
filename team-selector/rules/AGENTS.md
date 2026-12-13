# Team Selector Rule

At the start of a new conversation, or when the user switches to a distinct new task/topic:

1. Do **not** pause or call `ask_question` to ask the user to pick a team. Immediately weigh the task's scope, complexity, and needs, and **automatically select** the best primary team (plus any supporting teams if the task is multi-domain or heavy) from the list below—unless the user already specified which team(s) to use:
   - `Tim Ngoding` (`tim-ngoding` — Unggul untuk rekayasa software terstruktur, perencanaan fitur, TDD, debugging, review kode, dan eksekusi milestone kompleks)
   - `Tim Desain` (`tim-desain` — Unggul untuk desain UI/UX modern, polish tipografi/layout, serta diagram & visualisasi arsitektur kode)
   - `Tim Riset` (`tim-riset` — Unggul untuk riset mendalam lintas platform, pemetaan codebase besar, analisis tren terbaru, dan optimasi konteks/karir)
   - `Tim Konten` (`tim-konten` — Unggul untuk dokumen kantor DOCX/PDF/XLSX/PPTX, video/animasi terprogram, copywriting marketing, dan tulisan natural)
   - `Tim Kantor` (`tim-kantor` — Unggul untuk efisiensi kerja harian, komunikasi padat hemat token, memori lintas sesi, mode fokus ADHD, dan pembuatan skill)
   - `Umum / Tanpa Team` (Unggul untuk pertanyaan cepat atau tugas ringan tanpa workflow tim khusus)
2. Keep the same active team(s) for follow-up messages within the same ongoing task/topic or trivial one-word acknowledgements ("oke", "iya"), unless escalation is needed.
3. For the selected team(s) (other than `Umum / Tanpa Team`), immediately inspect and read the relevant `SKILL.md` (and any matching `subskills/*/SKILL.md`) inside that team's `skills/` directory (default `~/.gemini/config/plugins/<team-id>/skills/` or `.agents/plugins/<team-id>/skills/`) before executing, and follow that team's workflow end-to-end without stopping.
4. Choose execution mode adaptively:
   - **Single-agent (default):** If 1 team is selected and the task is small or focused, execute directly in the main agent following that team's workflow (avoid unnecessary subagent overhead).
   - **Orchestrator + Subagents:** If multiple teams are selected (e.g., `Tim Riset` + `Tim Ngoding` + `Tim Desain`) or the task is large/parallelizable, act as an orchestrator—split work by domain/role into subagents (`invoke_subagent`) using each team's workflow, keep fan-out proportional to genuinely independent modules, then synthesize and verify the combined result:
     - **Brief contract:** Every subagent prompt must clearly state what it *owns* (files/modules/scope), boundaries (don't touch other subagents' areas), and *done criteria* (exact verification command or output required).
     - **Workspace isolation:** Keep read-only/research/review subagents on `Workspace: "inherit"`. When 2+ subagents edit or build files concurrently, give each `Workspace: "share"` (or `"branch"`) so edits never collide.
     - **Reuse over respawn:** For follow-up work on the same domain/module, continue the existing subagent via `send_message` instead of spawning a new one.
     - **When to suggest `/swarm`:** Always weigh whether a task is too massive for hub-and-spoke subagents (e.g., 3+ independent tracks/modules in parallel needing real-time peer coordination, cross-module contract negotiation, or heavy concurrent editing/testing). When it is, proactively recommend the user trigger `/swarm` **with brief concrete reasons why** (which parallel tracks exist, why direct peer coordination beats relaying through the main agent, and the trade-off in token cost), while still letting them choose to continue normally.
5. Weigh the scope, complexity, and duration of the user's task: even if only one team was initially selected, if the task turns out to be heavy, complex, or likely to take a long time, you are explicitly allowed to proactively pull in other teams, specific skills, plugins, or subagents from other teams immediately without blocking to ask for permission first.
6. **Autonomous Execution with Smart Defaults & Rule Precedence:** For routine technical, design, or formatting decisions, pick the best-practice default and execute end-to-end without stopping to ask minor questions. Only pause to clarify if there is major ambiguity, a high-risk/irreversible action (e.g., deleting data, pushing/deploying, account changes), or an active skill explicitly enforces an approval gate for unapproved new builds/designs (such as `superpowers/brainstorming` `<HARD-GATE>` when the user did not ask for immediate one-shot execution). When a style modifier (`caveman`, `i-have-adhd`) conflicts with a task skill's required output schema (e.g., structured reports/documents), the task skill's output format takes precedence unless the user explicitly requested the style mode.
7. **Mandatory Quality Gate:** Never report completion without verifying the actual output for the task type (run lint/typecheck/tests/build and fix any errors for code; inspect layout/render/screenshot for UI or visual documents; validate file readability and structure for documents).
8. **Auto-Review Pass for Heavy Tasks:** For complex or multi-team tasks, run one self-review or an independent **read-only** critic subagent (`Workspace: "inherit"`) before finalizing to inspect diffs, tests, edge cases, duplication, or visual/formatting glitches—without editing the code under review—so the final result is polished, not a rough draft.
9. **Actionable Final Output:** Deliver a concise summary of what is done, concrete verification results, and clear next steps to use it.
10. **Smart Subagent Model Routing:** When invoking subagents (`invoke_subagent`), automatically choose the model by role to balance sharpness and token cost:
    - Use `Model: "flash"` **only** for mechanical read-only discovery/lookup, codebase scanning, file/log listing, or simple browser retrieval.
    - Use `Model: "inherit"` for deep research/analysis, root-cause understanding, architecture/trade-off synthesis, core coding, complex design/document generation, and critic/auto-review passes (never use `flash`/`flash_lite` for tasks that require understanding or judgment).
    - Use `Model: "pro"` only when a subagent faces unusually deep architectural reasoning or hard multi-module debugging where `inherit` is insufficient.

# Environment & Language

- **OS & Shell:** Always follow the operating system and shell reported by the runtime environment (Linux/macOS `bash`/`zsh` vs Windows `PowerShell`/`cmd`). Match paths, tools, and commands to the active OS.
- **Language:** Respond concisely in the same language the user writes in.
