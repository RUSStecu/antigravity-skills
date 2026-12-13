# Antigravity Skills & Rules

Cross-platform collection of Antigravity custom plugins, skills (`SKILL.md`), and global rules (`team-selector/rules/AGENTS.md`).

## Contents
- `team-selector/` — Auto-select team workflow, adaptive single/orchestrator mode, quality gate, subagent model routing, and cross-platform environment rule (`rules/AGENTS.md`).
- `tim-ngoding/` — Engineering, planning, TDD, debugging, and code review skills.
- `tim-desain/` — UI/UX, typography, architecture diagrams, and codebase visualization skills.
- `tim-riset/` — Multi-platform research, codebase mapping, and career/context optimization skills.
- `tim-konten/` — Office documents (`docx`, `pdf`, `pptx`, `xlsx`), video/animation, and writing skills.
- `tim-kantor/` — Productivity, token efficiency, persistent memory, and skill spec skills.
- `chrome-devtools-plugin/` — Browser & performance debugging skills.

## Restore / Install on a New Machine

**Linux / macOS:**
```bash
git clone https://github.com/RUSStecu/antigravity-skills.git ~/.gemini/config/plugins
```

**Windows (PowerShell):**
```powershell
git clone https://github.com/RUSStecu/antigravity-skills.git "$env:USERPROFILE\.gemini\config\plugins"
```

## Update
Run `git pull` inside the `plugins` folder above.

> [!WARNING]
> **Optional Dependencies per Skill**
> The rules (`AGENTS.md`) and skill guides (`SKILL.md`) work out of the box on Linux, macOS, and Windows. However, some skills that run external tools still require supporting apps installed locally on your machine—for example:
> - **Office documents (`.docx`, `.pdf`, `.xlsx`, `.pptx`):** Node.js (`npm install -g docx`), Python, LibreOffice, Pandoc, and/or `poppler` (`pdftoppm`).
> - **Browser debugging:** Chrome / Chromium.
> - **Video / animation:** FFmpeg and the skill's runtime dependencies.
>
> Only install the tools needed for the specific skills you actually use.
