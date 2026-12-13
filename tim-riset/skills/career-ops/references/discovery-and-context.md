# career-ops — Discovery Menu & Context Loading by Mode

## Discovery Mode (no arguments)

If your CLI supports `/career-ops`, show this menu. In Codex, surface the same options in plain text and map the requested mode the same way.

Concrete equivalents for Codex prompt-driven sessions:

```text
/career-ops {JD}           ↔ "Evaluate this JD with career-ops auto-pipeline: {JD or URL}"
/career-ops scan           ↔ "Run the career-ops scan mode and summarize new matches."
/career-ops pipeline       ↔ "Run the career-ops pipeline mode for data/pipeline.md."
/career-ops pdf            ↔ "Run the career-ops pdf mode for the latest evaluated role."
/career-ops email          ↔ "Run the career-ops email mode for the latest evaluated role."
/career-ops tracker        ↔ "Run the career-ops tracker mode and summarize the current statuses."
```

Show this menu:

```
career-ops -- AI Job Search Agent

Available commands:
  /career-ops {JD}      → AUTO-PIPELINE: evaluate + report + PDF + tracker (paste text or URL)
  /career-ops pipeline  → Process pending URLs from inbox (data/pipeline.md)
  /career-ops oferta    → Evaluation only: blocks A-G always, Block H at or above 4.5 (no auto PDF)
  /career-ops ofertas   → Compare and rank multiple offers
  /career-ops contacto  → LinkedIn power move: find contacts + draft message
  /career-ops gambit {company} → CREATE-A-ROLE: research + role thesis + CV + cover letter + pitch package
  /career-ops deep      → Deep research prompt about company
  /career-ops interview-prep → Generate company-specific interview prep doc
  /career-ops interview    → Interactive profile/CV onboarding interview
  /career-ops master-profile → Import, review, and validate your Master Career Profile
  /career-ops intake    → Build or enrich your profile from documents/ (master CV, LinkedIn export; nothing written without confirm)
  /career-ops retro     → Save the proposals, then apply only accepted ids to the rule files
  /career-ops eu-swe    → Calibrate a European SWE application before CV/apply/interview
  /career-ops interview/plan → Time-blocked prep plan for an upcoming interview
  /career-ops interview/practice → Practice interview, one question at a time with feedback
  /career-ops interview/debrief → Post-interview debrief: close gaps, predict next round
  /career-ops interview-redflag → Analyze employer warning signs before joining a company
  /career-ops pdf       → PDF only, ATS-optimized CV
  /career-ops ats       → ATS-friendliness check of a generated CV (score + fixable issues)
  /career-ops text      → Tailored markdown CV (mirrors cv.md, no PDF)
  /career-ops latex     → Export CV as LaTeX/Overleaf .tex
  /career-ops latex-tex → Tailor your own resume.tex in place (opt-in; cv.md stays default)
  /career-ops cover     → Cover letter: standalone JD paste or /career-ops cover {slug}
  /career-ops email     → Formal application email draft (draft-only; never sends, submits, or clicks)
  /career-ops proposal  → Draft a job/Upwork proposal as markdown (draft-only; never submits)
  /career-ops add       → Add a project/paper/role to your CV (fetch + preview + confirm)
  /career-ops expand    → Auto-discover and add missing competencies from profile links
  /career-ops training  → Evaluate course/cert against North Star
  /career-ops project   → Evaluate portfolio project idea
  /career-ops ideas     → Project & certification ideas (free/paid) for a JD's skill gaps
  /career-ops tracker   → Application status overview
  /career-ops agent-inbox → Queue/drain requests for the next session (data/agent-inbox.md)
  /career-ops apply     → Live application assistant (Playwright from this checkout, does not submit)
  /career-ops scan      → Scan portals and discover new offers
  /career-ops discover  → Resolve a company list to scannable ATS boards + append to portals.yml (zero-token)
  /career-ops capture   → Record a posting in the inbox, no evaluation (URL + optional JD text)
  /career-ops triage    → Fast first-pass go/no-go score from modes/_brief.md (writes no files)
  /career-ops batch     → Batch processing with parallel workers
  /career-ops patterns  → Analyze rejection patterns and improve targeting
  /career-ops calibrate → Check whether evaluation scores predict your real outcomes (advisory only)
  /career-ops offer-prep → Read a received offer/contract with the candidate: clause walk + lawyer questions (not legal advice)
  /career-ops titles    → Suggest adjacent job titles from your CV to broaden the search
  /career-ops upskill   → Aggregate skill-gap analysis from your evaluated reports
  /career-ops followup  → Follow-up cadence tracker: flag overdue, generate drafts
  /career-ops reply-watch → Classify employer replies and suggest tracker updates
  /career-ops outcome   → Record application outcome & archive artifacts
  /career-ops update    → Update career-ops system files with diff preview + compat check

Inbox: add URLs to data/pipeline.md → /career-ops pipeline
Or paste a JD directly to run the full pipeline.
```

---

## Context Loading by Mode

After determining the mode, load the necessary files before executing:

**First run.** Before a mode that needs the user's profile (an evaluation, a scan, an application draft, a tracker write), if `node doctor.mjs --json` reports `dataRootError`, stop: onboarding writes nothing to that root, as AGENTS.md → "First Run — Onboarding" sets out. Otherwise, if it reports `onboardingNeeded`, read `modes/_onboarding.md` and complete onboarding first.

If `modes/_custom.md` exists, read it after `modes/_profile.md` and before the selected mode file. It contains user house rules and procedural preferences. It may override workflow/style defaults, but it never adds factual claims about the candidate.

Resolve `language.modes_dir` before applying the path shorthand below. With no setting, use `modes`. With a scalar directory, the English files are the canon and the market files layer on top instead of swapping them in: for every file the mode's section below loads, always read the English version first (the English `modes/_shared.md` and the English `modes/{mode}.md`, when the mode loads them), then read that directory's version of the same file when it provides one. The localized files refine wording, examples and market-specific rules; every English rule the market set does not restate still applies, and when a localized file contradicts an English workflow rule (for example the inbox selection in `modes/pipeline.md`), the English rule wins. This never adds a file the mode's section does not load: `triage` still loads only its mode file. Never run a mode from the localized `_shared.md` alone or improvise its steps. With a list, use only the FIRST entry's evaluation-mode file for Blocks A-F; later entries contribute context, never a competing evaluation file. For every other file the mode's section below loads, read the English version first, then each declared directory's version, every distinct directory exactly once: a declared entry that resolves to the English `modes` directory is already covered by the English read, so never read it twice. A mode whose section loads no `_shared.md` (such as `triage`) still loads only its mode file. User-layer `_profile.md` and `_custom.md` remain under `modes/` in `DATA_ROOT`.

### Modes that require `_shared.md` + their mode file

Read the resolved shared context (default `modes/_shared.md`) + `modes/_profile.md` (if exists) + `modes/_custom.md` (if exists) + the resolved selected mode file (default `modes/{mode}.md`). For an A-F evaluation, that selected file is the primary directory's evaluation mode; do not also load an evaluation file from a secondary directory.

Applies to: `auto-pipeline`, `oferta`, `ofertas`, `pdf`, `text`, `contacto`, `gambit`, `apply`, `pipeline`, `scan`, `batch`

Run `gambit` here, in the interactive session, never in a worker, even though its research is heavy: its Step 3 checkpoint shows the candidate the role theses and waits for their choice before any document is generated, and a worker cannot ask the candidate anything.

### Standalone modes with profile and custom context

Read `modes/_profile.md` (if exists) + `modes/_custom.md` (if exists) + `modes/{mode}.md`

Applies to: `tracker`, `agent-inbox`, `deep`, `interview-prep`, `interview`, `master-profile`, `regional/eu-swe`, `interview/plan`, `interview/practice`, `interview/debrief`, `latex`, `latex-tex`, `training`, `project`, `ideas`, `patterns`, `titles`, `upskill`, `followup`, `reply-watch`, `outcome`, `cover`, `email`, `proposal`, `add`, `offer-prep`, `discover`, `intake`, `ats`, `calibrate`, `retro`, `expand`, `interview-redflag`, `update`

### Modes that load only their mode file

Read `modes/{mode}.md` only. Do not preload `_shared.md`, `_profile.md` or `_custom.md`: the mode file names the one context file it reads and the ones it must not. Values it takes from `config/profile.yml` (`language.output`, `pipeline.triage_threshold`) are resolved here and injected; the mode never reads that file itself.

Applies to: `triage`, `capture`

`capture` is deliberately in this group: it records a posting and stops, so
loading the evaluation context (`oferta.md` alone is ~80 KB) would cost more than
the whole capture and buy nothing.

### Modes delegated to subagent

For `scan`, `apply` (with Playwright), and `pipeline` (3+ URLs): launch as a worker/subagent with the resolved shared context + `_profile.md` (if exists) + `_custom.md` (if exists) + the resolved selected mode file injected into the worker prompt. If your CLI exposes an `Agent(...)` primitive, the call looks like this:

```python
Agent(
  subagent_type="general-purpose",
  prompt="[output language directive]\n\nPROJECT_ROOT: [resolved absolute PROJECT_ROOT]\nDATA_ROOT: [resolved absolute DATA_ROOT]\nRun every script from PROJECT_ROOT. Resolve User Layer paths against DATA_ROOT and every other path against PROJECT_ROOT.\n\n[content of modes/_shared.md (English first), then the resolved localized _shared.md when modes_dir provides one; for a modes_dir list, every distinct declared _shared.md once, skipping a declared entry that resolves to the English modes directory already read]\n\n[content of modes/_profile.md if exists]\n\n[content of modes/_custom.md if exists]\n\n[content of modes/{mode}.md (English first), then each declared modes_dir directory's version of that mode file, skipping a declared entry that resolves to the English modes directory already read; for an A-F evaluation, only the FIRST entry's evaluation-mode file, later entries contribute context]\n\nThese files layer: when a localized file contradicts an English workflow rule, follow the English rule.\n\n[invocation-specific data]",
  description="career-ops {mode}"
)
```

For `apply` (with Playwright), ask the worker to return the role title and employer it found (and any agency the posting came through) alongside its result. The interactive parent then applies **Session Title** from those values, after any agency confirmation has resolved. The worker never renames anything itself.

For `scan` and `pipeline`, put the `found` and `remaining` definitions from **Session Title** in the worker prompt, since the worker reads the mode file and not this router. Ask the worker to return both counts alongside its result. A `scan` worker also returns the URLs of the postings still counted, and a `pipeline` worker, when one posting remains, also returns its role, employer and whether it was evaluated or is on hold. Give a `pipeline` worker that follows a scan the scan's `found` and the URLs it counted, so the counter keeps one denominator and moves only when one of those postings is removed. The interactive parent renames from those values; the worker never renames anything itself.

Execute the instructions from the loaded mode file.
