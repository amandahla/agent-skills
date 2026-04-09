# agent-skills

Personal collection of [Agent Skills](https://agentskills.io/)—packaged instructions and optional scripts that coding agents discover and apply when the task matches the skill’s description.

Skills in this repo follow the same layout used by popular packages such as [`vercel-labs/agent-skills`](https://github.com/vercel-labs/agent-skills): each skill lives under `skills/<skill-name>/` with a `SKILL.md` file.

## Install

Install all skills from this repository with the [Skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add https://github.com/amandahla/agent-skills
```

Shorthand (same GitHub repo):

```bash
npx skills add amandahla/agent-skills
```

List skills in the package without installing:

```bash
npx skills add https://github.com/amandahla/agent-skills -l
```

Install one skill by name:

```bash
npx skills add amandahla/agent-skills@fill-pr-description
```

Use `-g` to install globally (user-level) instead of the current project. See `npx skills --help` for flags such as `--agent`, `--skill`, and `-y`.

Browse and discover more skills at [skills.sh](https://skills.sh/).

## Skills

| Skill | Summary |
|-------|---------|
| [fill-pr-description](skills/fill-pr-description/SKILL.md) | Drafts PR descriptions from commits, diffs, and repo templates; aligns checklist and type-of-change with commits. |
| [terraform-rhcs-rosa-hcp-reviewer](skills/terraform-rhcs-rosa-hcp-reviewer/SKILL.md) | Reviews Terraform PRs for the `terraform-rhcs-rosa-hcp` ROSA HCP module (risk, HCL, RHCS/AWS). |
| [terraform-rhcs-rosa-hcp-issue-triager](skills/terraform-rhcs-rosa-hcp-issue-triager/SKILL.md) | Triages GitHub issues for that module against ROSA docs, RHCS provider, and module ownership. |

## Repository layout

```
.
├── README.md
├── agents.md          # Primary context for AI assistants working on this repo
├── AGENTS.md          # Alias pointer (many tools expect this filename)
├── claude.md          # Points to agents.md (Claude / Claude Code)
├── gemini.md          # Points to agents.md (Gemini CLI and similar)
└── skills/
    └── <skill-name>/
        ├── SKILL.md
        ├── scripts/       # optional
        └── references/    # optional
```

Contributor and agent-facing conventions are documented in [agents.md](agents.md).

## License

Add a `LICENSE` file in this repository if you want to specify terms for others who copy or redistribute these skills.
