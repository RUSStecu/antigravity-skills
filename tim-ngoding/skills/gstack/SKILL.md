---
name: gstack
description: "Garry Tan GStack: CEO/Eng review, QA, shipping, benchmark, dan workflow produktif."
---

# gstack

Garry Tan GStack: CEO/Eng review, QA, shipping, benchmark, dan workflow produktif.

This bundle contains **74** sub-skills. When a task matches one below, read its `SKILL.md` file with `read_file` before acting:

| Sub-skill | Description | File |
| :--- | :--- | :--- |
| `alpha` | Fixture dispatcher with a mode table and forced-read references. | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/alpha/SKILL.md` |
| `autoplan` | Auto-review pipeline: runs CEO, design, eng and DX reviews in order, auto-deciding. Use for: run all reviews, automat... | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/autoplan/SKILL.md` |
| `benchmark` | Web performance regression detection. Use for: web performance benchmark, check page speed. (gstack) | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/benchmark/SKILL.md` |
| `benchmark-models` | Cross-model benchmark for gstack skills. Use for: cross model benchmark, compare claude gpt gemini. (gstack) | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/benchmark-models/SKILL.md` |
| `beta` | Clean fixture tool skill with no forced reads and no mode table. | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/beta/SKILL.md` |
| `browse` | Drive a real browser via Aside: open pages, click flows, take screenshots, check console. Use for: browse a page, ope... | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/browse/SKILL.md` |
| `build-check` | Use when coding: run the checks and tests /gstack-ship picks until green. Use for: run the checks, make the tests pas... | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/build-check/SKILL.md` |
| `canary` | Post-deploy canary monitoring. Use for: monitor after deploy, canary check. (gstack) | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/canary/SKILL.md` |
| `captain` | Control a crew of coding agents (/crew): lanes send READY; controller merges trains, keeps the digest, and fixes flak... | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/captain/SKILL.md` |
| `careful` | Safety guardrails for destructive commands. Use for: be careful, warn before destructive, safety mode. (gstack) | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/careful/SKILL.md` |
| `ci-audit` | Audit GitHub Actions workflows, runner spend, cache reuse, concurrency, and VM defaults. Use for: ci audit, audit git... | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/ci-audit/SKILL.md` |
| `codex` | OpenAI Codex CLI wrapper — three modes. Use for: codex review, second opinion, outside voice challenge. (gstack) | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/codex/SKILL.md` |
| `context-restore` | Restore working context from /context-save. Use for: resume where i left off, restore context, where was i. (gstack) | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/context-restore/SKILL.md` |
| `context-save` | Save working context. Use for: save progress, save state, save my work, context save. (gstack) | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/context-save/SKILL.md` |
| `design-consultation` | Design consultation: researches your space, proposes a complete design system, and previews fonts and colors. Use for... | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/design-consultation/SKILL.md` |
| `design-html` | Design finalization: generates production-quality Pretext-native HTML/CSS. Use for: build the design, code the mockup... | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/design-html/SKILL.md` |
| `design-motion` | Design motion: animate UI in code, or loop an approved design as MP4/GIF. Use for: animate this component, animate th... | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/design-motion/SKILL.md` |
| `design-review` | Designer's eye QA: finds and fixes visual, spacing, hierarchy issues; --build checks UI while you build it. Use for: ... | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/design-review/SKILL.md` |
| `design-shotgun` | Design shotgun: generate AI design variants, open a comparison board, get feedback, iterate. Use for: explore design ... | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/design-shotgun/SKILL.md` |
| `design-taste` | Measure a URL or image into a taste specimen canvas with verified tokens and DESIGN.md. (gstack) | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/design-taste/SKILL.md` |
| `deslop-shared-libs` | Find worthwhile shared-code extractions in recent work. Use for: find code worth sharing. (gstack) | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/deslop-shared-libs/SKILL.md` |
| `devex-review` | Live developer experience audit. Use for: live dx audit, test developer experience. (gstack) | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/devex-review/SKILL.md` |
| `diagram` | Turn English or mermaid into a diagram triplet: source, editable .excalidraw file, and rendered SVG + PNG. Use for: m... | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/diagram/SKILL.md` |
| `digital-twin` | Use when testing or verifying external APIs, webhooks, OAuth, billing, email, multi-service workers without live keys... | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/digital-twin/SKILL.md` |
| `document-generate` | Generate missing documentation from scratch for a feature, module, or entire project. Use for: write docs for this, g... | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/document-generate/SKILL.md` |
| `document-release` | Release documentation audit. Use for: update docs after ship, document what changed. (gstack) | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/document-release/SKILL.md` |
| `eval-plan` | Preregister a paid eval (bars, arms, decoys, stop rules), dry-run it at zero cost, then run a three-item priced pilot... | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/eval-plan/SKILL.md` |
| `freeze` | Restrict file edits to a specific directory for the session. Use for: freeze edits to directory, lock editing scope. ... | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/freeze/SKILL.md` |
| `gstack` | Picks the right gstack skill: planning, review, QA, shipping, docs, security or design. Use for: gstack, which gstack... | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/gstack/SKILL.md` |
| `gstack-openclaw-ceo-review` | Use when asked to review a plan, challenge a proposal, run a CEO review, poke holes in an approach, think bigger abou... | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/gstack-openclaw-ceo-review/SKILL.md` |
| `gstack-openclaw-office-hours` | Use when asked to brainstorm, evaluate whether an idea is worth building, run office hours, or think through a new pr... | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/gstack-openclaw-office-hours/SKILL.md` |
| `gstack-openclaw-retro` | Weekly engineering retrospective. Analyzes commit history, work patterns, and code quality metrics with persistent hi... | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/gstack-openclaw-retro/SKILL.md` |
| `gstack-plan` | Use before building a feature: challenge the scope, then review architecture, code quality, tests and performance, an... | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/gstack-plan/SKILL.md` |
| `gstack-review` | ALWAYS read first for any branch, diff, or PR review — read-only, git diff, or custom output format included: find re... | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/gstack-review/SKILL.md` |
| `gstack-upgrade` | Upgrade gstack to the latest version. Use for: upgrade gstack, update gstack version. | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/gstack-upgrade/SKILL.md` |
| `guard` | Full safety mode: destructive command warnings + directory-scoped edits. Use for: full safety mode, guard against mis... | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/guard/SKILL.md` |
| `hackernews-frontpage` | Scrape the Hacker News front page (titles, points, comment counts). | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/hackernews-frontpage/SKILL.md` |
| `health` | Code quality dashboard. Use for: code health check, quality dashboard. (gstack) | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/health/SKILL.md` |
| `ios-clean` | Remove the DebugBridge SPM package and all #if DEBUG wiring from an iOS app. Use for: clean the ios debug bridge, rem... | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/ios-clean/SKILL.md` |
| `ios-design-review` | Visual design audit for iOS apps on real hardware. Use for: review the ios design, audit the iphone app visuals. (gst... | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/ios-design-review/SKILL.md` |
| `ios-fix` | Autonomous iOS bug fixer. Use for: fix this ios bug, patch the iphone app. (gstack) | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/ios-fix/SKILL.md` |
| `ios-qa` | Live-device iOS QA for SwiftUI apps. Use for: ios qa, test the iphone app, test the ipad app. (gstack) | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/ios-qa/SKILL.md` |
| `ios-sync` | Regenerate the iOS debug bridge against the latest upstream gstack templates. Use for: resync the ios debug bridge, r... | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/ios-sync/SKILL.md` |
| `land-and-deploy` | Land and deploy workflow. Use for: merge and deploy, land the pr, ship to production. (gstack) | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/land-and-deploy/SKILL.md` |
| `landing-report` | Read-only queue dashboard for workspace-aware ship. Use for: landing report, version queue, ship queue. (gstack) | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/landing-report/SKILL.md` |
| `learn` | Manage project learnings. Use for: show learnings, learn my taste. | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/learn/SKILL.md` |
| `make-pdf` | Read first before any PDF — skip ReportLab, WeasyPrint or fpdf: one command turns markdown into a PDF. Use for: creat... | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/make-pdf/SKILL.md` |
| `modernize` | Bring an aging PR onto its current base and decide: MODERNIZE, REWORK or CLOSE. Use for: modernize this pr, rebase th... | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/modernize/SKILL.md` |
| `office-hours` | YC Office Hours — two modes. Use for: brainstorm this, is this worth building. (gstack) | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/office-hours/SKILL.md` |
| `open-gstack-browser` | Launch GStack Browser — AI-controlled Chromium with the sidebar extension baked in. Use for: open gstack browser, lau... | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/open-gstack-browser/SKILL.md` |
| `pair-agent` | Pair a remote AI agent with your browser. Use for: pair with agent, connect remote agent. (gstack) | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/pair-agent/SKILL.md` |
| `plan-ceo-review` | CEO/founder-mode plan review. Use for: think bigger, expand scope, strategy review. (gstack) | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/plan-ceo-review/SKILL.md` |
| `plan-design-review` | Designer's eye plan review — interactive, like CEO and Eng review. Use for: design plan review, review ux plan. (gstack) | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/plan-design-review/SKILL.md` |
| `plan-devex-review` | Interactive developer experience plan review. Use for: developer experience review, dx plan review. (gstack) | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/plan-devex-review/SKILL.md` |
| `plan-eng-review` | Use when planning a feature or reviewing a plan: locks in architecture, data flow, edge cases, tests. Use for: plan a... | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/plan-eng-review/SKILL.md` |
| `plan-tune` | Self-tuning question sensitivity + developer psychographic for gstack (v1: observational). Use for: tune questions, s... | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/plan-tune/SKILL.md` |
| `port` | Plan capped migration slices, track trunk drift, verify base syncs, and run isolated mutation audits for large rewrit... | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/port/SKILL.md` |
| `qa` | Use when you test the site, API or CLI and fix bugs. Use for: qa test this, find bugs on site, test the site. (gstack) | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/qa/SKILL.md` |
| `qa-only` | Report browser/API/CLI/job/worker/webhook bugs. Use for: qa report only, just report bugs, test but dont fix. (gstack) | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/qa-only/SKILL.md` |
| `retro` | Weekly engineering retrospective. Use for: weekly retro, what did we ship. (gstack) | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/retro/SKILL.md` |
| `review` | Use when you review a diff before it lands: local changes, a branch or a PR. Use for: review my changes, look over my... | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/review/SKILL.md` |
| `runaway-stopper` | Find runaway Capy threads and subagents, stop or rotate them safely, and prevent repeats. Use for: find runaway threa... | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/runaway-stopper/SKILL.md` |
| `scrape` | Pull data from a web page through the Aside browser — your real, already signed-in sessions. Use for: scrape this pag... | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/scrape/SKILL.md` |
| `setup-browser-cookies` | Import cookies from your real Chromium browser into the headless browse session. Use for: import browser cookies, log... | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/setup-browser-cookies/SKILL.md` |
| `setup-deploy` | Configure deployment settings for /land-and-deploy. Use for: configure deploy, setup deployment. | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/setup-deploy/SKILL.md` |
| `setup-gbrain` | Set up gbrain: install the CLI, initialize a PGLite or Supabase brain, register MCP and trust. Use for: setup gbrain,... | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/setup-gbrain/SKILL.md` |
| `ship` | Ship it: merge the base, run tests, review the diff, bump VERSION and CHANGELOG, push and create a PR. Use for: ship ... | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/ship/SKILL.md` |
| `skillify` | Codify the most recent successful /scrape flow into a permanent browser-skill on disk. Use for: skillify, codify this... | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/skillify/SKILL.md` |
| `spec` | Turn vague intent into a precise, executable spec in five phases. Use for: spec this out, file an issue, write up a t... | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/spec/SKILL.md` |
| `sync-gbrain` | Keep gbrain current with this repo and refresh agent search guidance in CLAUDE.md and AGENTS.md. Use for: sync gbrain... | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/sync-gbrain/SKILL.md` |
| `test-audit` | Find low-value or duplicate tests and the test-only code they keep alive. Use for: audit the test suite, find low-val... | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/test-audit/SKILL.md` |
| `ubicloud` | Run a suite, build or eval on an ephemeral 4-vCPU Ubicloud VM with reaper and watchdog. Use for: run on ubicloud, ubi... | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/ubicloud/SKILL.md` |
| `unfreeze` | Clear the freeze boundary set by /freeze, allowing edits to all directories again. Use for: unfreeze edits, unlock al... | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/unfreeze/SKILL.md` |
| `write-skill` | Write or slim an agent skill without bloat: edit ladder, levels, drift and size checks, full diets. Use for: write a ... | `~/.gemini/config/plugins/tim-ngoding/skills/gstack/subskills/write-skill/SKILL.md` |
