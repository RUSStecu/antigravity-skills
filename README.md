# Antigravity Skills & Rules

Cross-platform collection of Antigravity custom plugins, domain skill bundles (`SKILL.md`), and an always-on global orchestration rule (`team-selector/rules/AGENTS.md`).

> [!IMPORTANT]
> **Built for Antigravity:** `team-selector/rules/AGENTS.md` uses Antigravity-native primitives (`invoke_subagent`, `send_message`, `ask_question`, `flash`/`inherit`/`pro` model routing, workspace isolation, and `/swarm`). While the skill guides are portable across Linux, macOS, and Windows, the auto-orchestration rule specifically targets Google Antigravity.

## Plugins Included

| Plugin | Components | Purpose |
| :--- | :--- | :--- |
| `team-selector/` | 1 always-on rule (`rules/AGENTS.md`) | Automatically picks the right team(s), chooses single-agent vs orchestrator mode, enforces quality gates, and routes subagent models (`flash` / `inherit` / `pro`). |
| `tim-ngoding/` | 6 skills (`bmad-method`, `gsd-core`, `gstack`, `mattpocock-skills`, `ponytail`, `superpowers`) | Structured engineering, specs, planning, TDD, debugging, and code review. |
| `tim-desain/` | 6 skills (`archify`, `diagram-design`, `impeccable`, `taste-skill`, `ui-ux-pro-max`, `understand-anything`) | UI/UX systems, frontend polish, architecture diagrams, and codebase visualization. |
| `tim-riset/` | 6 skills (`agent-reach`, `career-ops`, `graphify`, `headroom`, `last30days`, `rea-agents`) | Multi-platform research, knowledge-graph mapping, token compression, and job/research workflows. |
| `tim-konten/` | 6 skills (`anthropic-skills`, `humanizer`, `hyperframes`, `marketing-skills`, `openmontage`, `ppt-master`) | Office documents (`.docx`, `.pdf`, `.pptx`, `.xlsx`), HTML/AI video & animation, copywriting, and natural prose editing. |
| `tim-kantor/` | 6 skills (`agentskills-spec`, `caveman`, `claude-mem`, `ecc`, `i-have-adhd`, `karpathy-skills`) | Productivity patterns, concise communication, cross-session memory patterns, and skill authoring specs. |

*(Optional companion: install **Chrome DevTools** directly from the Antigravity Marketplace if you want browser/performance debugging; `chrome-devtools-plugin/` is intentionally excluded from git so Marketplace auto-updates never conflict.)*

## Safe Installation (Recommended)

Do **not** `git clone` directly into `~/.gemini/config/plugins/` if that folder already exists (e.g., from Marketplace plugins)—`git clone` refuses non-empty directories. Clone into a temporary/staging directory first, then install only the plugins you want.

**Linux / macOS:**
```bash
git clone --depth 1 https://github.com/RUSStecu/antigravity-skills.git ~/antigravity-skills
cd ~/antigravity-skills
for p in team-selector tim-ngoding tim-desain tim-riset tim-konten tim-kantor; do
  agy plugin install "./$p"
done
```

**Windows (PowerShell):**
```powershell
git clone --depth 1 https://github.com/RUSStecu/antigravity-skills.git "$env:USERPROFILE\antigravity-skills"
cd "$env:USERPROFILE\antigravity-skills"
foreach ($p in "team-selector","tim-ngoding","tim-desain","tim-riset","tim-konten","tim-kantor") {
  agy plugin install ".\$p"
}
```

### Verify Installation
```bash
agy plugin list
for p in team-selector tim-ngoding tim-desain tim-riset tim-konten tim-kantor; do
  agy plugin validate --strict "./$p"
done
```

### Update
Pull the latest changes inside your cloned folder and re-run `agy plugin install ./<plugin>` (or copy updated folders):
```bash
cd ~/antigravity-skills && git pull
```

## How Bundle Routing Works

Each `tim-*/skills/<bundle>/SKILL.md` is an entry point (kept under Antigravity's 24,000-byte load cap; larger catalogs/references live in `references/`). Multi-skill bundles index sub-skills in `subskills/<name>/SKILL.md` so Antigravity only loads sub-skills on demand via `read_file` without bloating startup context.

> [!CAUTION]
> **Security, Guardrails & Hook Compatibility**
> - **Browser cookies (`gstack/browse`):** Supports importing local browser cookies via `/setup-browser-cookies`. Its guardrails are prompt-level instructions, not sandboxing—review before allowing access to authenticated profiles.
> - **Third-party LLM proxy (`caveman-setup`):** Routes LLM traffic through a third-party gateway if explicitly configured (`CAVE_API_KEY`). Do not run without reviewing.
> - **Remote installers (`curl | sh`):** Setup guides in `claude-mem/openclaw`, `openmontage/media-use`, and `gstack-upgrade` contain `curl | bash` commands without pinned checksums. Inspect any installer script before running it.
> - **Claude Code hooks are NOT active automatically:** Guardrail/observer skills ported from Claude Code (`gstack/careful`, `gstack/freeze`, `ecc/continuous-learning-v2`) expect Claude Code hook configs (`~/.claude/settings.json`), not Antigravity `hooks.json`. Do not assume automated hook blocking is enforced unless you configure Antigravity `hooks.json` yourself.

> [!WARNING]
> **Optional Local Dependencies per Skill**
> Rules (`AGENTS.md`) and `SKILL.md` guides work across Linux, macOS, and Windows, but execution scripts for certain domains require local tools:
> - **Office documents (`.docx`, `.pdf`, `.xlsx`, `.pptx`):** Node.js (`npm install -g docx`), Python 3, LibreOffice, Pandoc, and/or `poppler` (`pdftoppm`).
> - **Browser automation / UI checks:** Chrome/Chromium and Node.js/Playwright.
> - **Video / animation:** FFmpeg (`ffmpeg`/`ffprobe`), Bun or Node.js, Python (`manim`).
>
> Only install the runtimes needed for the specific skills you use.

## License & Credits

Original glue, manifests, and `team-selector/rules/AGENTS.md` are licensed under [MIT](LICENSE). Third-party skill bundles remain under their respective upstream licenses—including **AGPL-3.0** (`openmontage`) and **CC BY-NC-SA 4.0** (`openmontage/subskills/manimgl-best-practices`). See [NOTICE.md](NOTICE.md) for the complete list of upstream repositories and licenses.
