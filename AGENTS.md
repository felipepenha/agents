# Repository Instructions for Agents

When working in this repository, always keep the root [`README.md`](README.md) synchronized with the available skills and rules.

## Keeping `README.md` Synchronized

Whenever you add, update, rename, or remove any skill under `.agents/skills/` or any rule under `.agents/rules/`:

1. **Skills index (`## Skills` in `README.md`):**
   - Every skill directory in `.agents/skills/<name>/` must have an entry in the `## Skills` table in `README.md`.
   - Include an accurate summary, links to the skill's `README.md` (when present) and `SKILL.md`, and its `npx skills add https://github.com/felipepenha/agents --skill <name>` command.
2. **Rules index (`## Rules` in `README.md`):**
   - Every rule in `.agents/rules/` must have an entry in the `## Rules` table in `README.md`.
   - Include an accurate summary, its `trigger` mode (if specified in frontmatter), and a link to its `README.md` (if structured as a directory) or `.md` file.
3. **Installation instructions:**
   - Keep the `## Installing in New Repositories or Directories` section of `README.md` accurate if directory layout or installation commands change.
   - Always include **Claude Code** installation instructions in the root `README.md` and in every skill's `README.md`:
     - For skills: `npx skills add https://github.com/felipepenha/agents --skill <name> -a claude-code` (installs to `.claude/skills/`) and `-a claude-code -g` (installs globally to `~/.claude/skills/`).
     - For rules (in root `README.md`): include `.claude/rules/` copy instructions alongside `.agents/rules/`.

## Claude Code Portability

- Keep `SKILL.md`, helper scripts, and skill tests free of hardcoded `.agents/` paths so skills work seamlessly whether installed under `.agents/skills/` or `.claude/skills/`.

## Skill Frontmatter Metadata

Every skill under `.agents/skills/<name>/SKILL.md` must declare `name`, `description`, `license`, `compatibility` (concise OS/runtime/network requirements, max 500 characters), and `metadata` (`author`, a quoted semver `version` bumped whenever the skill changes, and `repository` pointing to `https://github.com/felipepenha/agents`):

```yaml
---
name: my-skill
description: Explains what the skill does and when to trigger it.
license: MIT (see LICENSE)
compatibility: Requires macOS or Linux and Python 3.11+.
metadata:
  author: felipepenha
  version: "1.0.0"
  repository: https://github.com/felipepenha/agents
---
```

## Licensing for Standalone Artifacts

- Every directory-based artifact under `.agents/` (skills in `.agents/skills/<name>/`, and any future tools, plugins, or directory-packaged rules) must include a sibling `LICENSE` file matching the root [`LICENSE`](LICENSE) so it remains self-contained when installed standalone or via `npx skills add`.
- Single-file rules (such as `.agents/rules/<name>.md`) are covered by the root `LICENSE` unless packaged as a directory.

## Verification Before Finishing

- Verify that every directory-based artifact under `.agents/` contains a sibling `LICENSE` file.
- Verify that every skill's `SKILL.md` frontmatter includes `license`, `compatibility`, `metadata.author`, `metadata.version`, and `metadata.repository`.
- Verify that all relative links in `README.md` resolve to existing files in the repository.
- If a modified skill includes a `tests/` directory, run its offline test suite with bytecode disabled (`-B`) so `__pycache__` / `.pyc` files are never left inside skill directories (for example: `python3 -B -m unittest discover -s .agents/skills/<name>/tests -v`).
- Run the NVIDIA SkillSpector static compliance scan against `.agents/skills` (matching [`.github/workflows/skillspector.yml`](.github/workflows/skillspector.yml)) and ensure it passes before concluding changes to any skill.
