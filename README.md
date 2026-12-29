# Science Buddy Audit Workflows (`skills`)

Plain-Markdown workflow playbooks for finding, vetting, and preparing scientific papers for independent computational replication audits under [`science-buddy-audits`](https://github.com/science-buddy-audits).

No third-party skill registries or installers required — every workflow here is a standalone Markdown file you can read directly, paste into any AI coding agent, or clone locally.

## Available Workflows

| Workflow | Purpose | Output |
| --- | --- | --- |
| [`find-auditable-papers/SKILL.md`](find-auditable-papers/SKILL.md) | Find and vet published papers with open manuscripts, complete publicly downloadable datasets, and computationally reproducible methods. | A vetted nomination ready to submit to [`science-buddy-audits/audit-requests`](https://github.com/science-buddy-audits/audit-requests). |

## How to Use

Pick whichever style fits your setup:

1. **Direct prompt / paste:** Copy `find-auditable-papers/SKILL.md` (or pass its raw GitHub URL) to your coding agent along with a topic, journal, or seed paper (e.g., *"Follow `find-auditable-papers/SKILL.md` to find 3 auditable clinical ML papers from 2023–2025"*).
2. **Local install.** Clone this repository outside your skills directory. Copy or symlink `find-auditable-papers` into the target skills directory so the final path is `<skills_dir>/find-auditable-papers/SKILL.md`:
   ```bash
   git clone https://github.com/science-buddy-audits/skills.git science-buddy-skills
   mkdir -p .agents/skills
   cp -r science-buddy-skills/find-auditable-papers .agents/skills/
   ```
   Do not run `git clone` inside a skills directory. That command creates an extra `skills/` directory, such as `.agents/skills/skills/find-auditable-papers/SKILL.md`. Agents that scan one level under `skills/`, such as Antigravity and Oh My Pi, skip deeper subdirectories.

### Skill paths by provider

Each skill uses the `<skills_dir>/<skill_name>/SKILL.md` layout. Choose a `<skills_dir>` for your agent from the table below.

| Provider | Project paths | User and global paths | Notes |
| --- | --- | --- | --- |
| Antigravity | `.agents/skills/`, `.agent/skills/` | `~/.gemini/config/skills/`, `~/.agents/skills/`, `~/.gemini/antigravity-cli/skills/`, `~/.gemini/skills/` | The `agy` command checks parent directories up to the repository root and scans one level under `skills/`. Antigravity App, Antigravity IDE, and `agy` read `~/.gemini/config/skills/` first among global directories, then `~/.agents/skills/`. The `agy` command also reads `~/.gemini/antigravity-cli/skills/` and `~/.gemini/skills/`. |
| OpenAI Codex | `.agents/skills/`, `.codex/skills/` | `~/.agents/skills/`, `~/.codex/skills/`, `/etc/codex/skills/` | The `codex` command checks parent directories up to the repository root for `.agents/skills/`. OpenAI Codex keeps `~/.codex/skills/` for backward compatibility and reads `/etc/codex/skills/` for admin skills. |
| Oh My Pi | `.omp/skills/`, `.agents/skills/`, `.agent/skills/`, `.claude/skills/`, `.codex/skills/` | `~/.omp/agent/skills/`, `~/.agents/skills/`, `~/.agent/skills/`, `~/.claude/skills/` | The `omp` command checks `.omp/skills/` and `~/.omp/agent/skills/` first. The skill loaders in Oh My Pi scan one level under `skills/` and do not recurse into subdirectories. |
| Pi | `.pi/skills/`, `.agents/skills/` | `~/.pi/agent/skills/`, `~/.agents/skills/` | The `pi` command checks parent directories up to the repository root for `.agents/skills/`. |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` | Claude Code reads `.claude/skills/` in a project and `~/.claude/skills/` for a user. |
| Cursor | `.cursor/skills/`, `.agents/skills/`, `.cursor/rules/` | `~/.cursor/skills/`, `~/.agents/skills/` | Cursor reads Agent Skills from `.cursor/skills/` and `.agents/skills/`, alongside rules in `.cursor/rules/`. |

## Submitting Nominated Papers

All vetted paper nominations go to **[`science-buddy-audits/audit-requests`](https://github.com/science-buddy-audits/audit-requests)** via the [Nominate a Paper](https://github.com/science-buddy-audits/audit-requests/issues/new?template=nominate-paper.yml) issue form.

Please use **this** repository's Issues tab only for improving the workflow instructions themselves.

## License

MIT — see [`LICENSE`](LICENSE).
