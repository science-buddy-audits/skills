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
2. **Local clone:** Clone this repository into your workspace or agent skills directory (e.g., `.agents/skills/`, `.claude/skills/`, or `.cursor/rules/`):
   ```bash
   git clone https://github.com/science-buddy-audits/skills.git
   ```

## Submitting Nominated Papers

All vetted paper nominations go to **[`science-buddy-audits/audit-requests`](https://github.com/science-buddy-audits/audit-requests)** via the [Nominate a Paper](https://github.com/science-buddy-audits/audit-requests/issues/new?template=nominate-paper.yml) issue form.

Please use **this** repository's Issues tab only for improving the workflow instructions themselves.

## License

MIT — see [`LICENSE`](LICENSE).
