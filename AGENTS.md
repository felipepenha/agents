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

## Verification Before Finishing

- Verify that all relative links in `README.md` resolve to existing files in the repository.
- If a modified skill includes a `tests/` directory, run its offline test suite with bytecode disabled (`-B`) so `__pycache__` / `.pyc` files are never left inside skill directories (for example: `python3 -B -m unittest discover -s .agents/skills/<name>/tests -v`).
- Run the NVIDIA SkillSpector static compliance scan against `.agents/skills` (matching [`.github/workflows/skillspector.yml`](.github/workflows/skillspector.yml)) and ensure it passes before concluding changes to any skill.
