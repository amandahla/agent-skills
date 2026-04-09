# Repository context for AI assistants

This repository publishes **Agent Skills** in the open [Agent Skills](https://agentskills.io/) format. Skills are folders containing a `SKILL.md` file (YAML frontmatter + instructions) and optional `scripts/`, `references/`, or other assets.

## Layout

| Path | Purpose |
|------|---------|
| `skills/<skill-name>/` | One skill per directory; name uses lowercase letters, numbers, hyphens |
| `skills/<skill-name>/SKILL.md` | Required: `name` and `description` in frontmatter, then markdown body |
| `skills/<skill-name>/scripts/` | Optional: helper scripts |
| `skills/<skill-name>/references/` | Optional: extra docs the agent reads when needed |

Do not add unrelated project files under `skills/` except as part of a skill package.

## When editing or adding skills

1. **Frontmatter**: Every `SKILL.md` must include `name` (unique, ≤64 chars, match directory name) and `description` (≤1024 chars, third person, include *what* and *when* to use the skill).
2. **Discovery**: The `description` field is what agents use to decide whether to load the skill; make it specific and include trigger terms.
3. **Size**: Keep the main `SKILL.md` focused; move long reference material to `references/` and link one level deep.
4. **Quality**: Match the tone and structure of existing skills in this repo; avoid time-sensitive claims unless clearly marked.

## Consumers install via Skills CLI

Users typically install with:

```bash
npx skills add https://github.com/amandahla/agent-skills
```

They can list packages in a repo with `npx skills add <url> -l` and install a single skill with `npx skills add <owner/repo@skill-name>`.

## Human maintainer notes

- Prefer small, reviewable PRs per skill or logical change.
- Update the skill table in `README.md` when adding or renaming skills.
