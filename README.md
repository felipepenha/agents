# Agents

Agent harness configurations, reusable skills, and rules.

## Installing in New Repositories or Directories

### Skills (via `npx skills`)

From the root of any directory or repository where you want to install a skill:

```bash
# Install a single skill into the current directory / repository
npx skills add https://github.com/felipepenha/agents --skill <skill-name>

# Install all skills from this repository into the current directory / repository
npx skills add https://github.com/felipepenha/agents

# Install a skill globally across all your projects
npx skills add https://github.com/felipepenha/agents --skill <skill-name> -g

# Install specifically for Claude Code (.claude/skills/ locally, or ~/.claude/skills/ with -g)
npx skills add https://github.com/felipepenha/agents --skill <skill-name> -a claude-code
npx skills add https://github.com/felipepenha/agents --skill <skill-name> -a claude-code -g
```

### Rules

Copy a rule markdown file into `.agents/rules/` (Antigravity / cross-agent) or `.claude/rules/` (Claude Code) in your target directory or repository:

```bash
# Antigravity / cross-agent (.agents/rules/)
mkdir -p .agents/rules
curl -fsSL https://raw.githubusercontent.com/felipepenha/agents/main/.agents/rules/<rule-name>.md \
  -o .agents/rules/<rule-name>.md

# Claude Code (.claude/rules/)
mkdir -p .claude/rules
curl -fsSL https://raw.githubusercontent.com/felipepenha/agents/main/.agents/rules/<rule-name>.md \
  -o .claude/rules/<rule-name>.md
```

> **Note for Claude Code:** Claude Code loads `.claude/rules/*.md` automatically (and uses `paths:` frontmatter for scoped rules rather than Antigravity's `trigger: manual`).

## Skills

| Skill | Description | Documentation | Install |
| --- | --- | --- | --- |
| `colab-cli` | Manage Google Colab VM sessions via `google-colab-cli` (`PATH`, project `uv` env, or zero-install `uvx`). | [README](.agents/skills/colab-cli/README.md) · [SKILL.md](.agents/skills/colab-cli/SKILL.md) | `npx skills add https://github.com/felipepenha/agents --skill colab-cli` |

## Rules

| Rule | Trigger | Description | File |
| --- | --- | --- | --- |
| `nyt-header` | `manual` | Apply New York Times (NYT) headline capitalization style to Markdown headers. | [nyt-header.md](.agents/rules/nyt-header.md) |

## Security & Compliance

All skills under `.agents/skills/` are scanned automatically by [NVIDIA SkillSpector](https://github.com/NVIDIA/SkillSpector) via [`.github/workflows/skillspector.yml`](.github/workflows/skillspector.yml) on pushes to `main`, pull requests targeting `main` (opened, updated, or reopened), and merges to `main`.

To run the static compliance scan locally before pushing (requires Python 3.13 via `uv` and no `__pycache__` directories under `.agents/skills/`):

```bash
find .agents/skills -name '__pycache__' -exec rm -rf {} +
for skill_dir in .agents/skills/*/; do
  uvx --python 3.13 --from git+https://github.com/NVIDIA/skillspector.git@02894ec5b8a0a70637df5a6b45763de92940cedd \
    skillspector scan "$skill_dir" --no-llm --baseline .github/skillspector-baseline.yaml --fail-on-findings
done
```

## Repository Guidelines

Agents working in this repository must follow [`AGENTS.md`](AGENTS.md) to keep this `README.md` index synchronized whenever skills or rules change.
