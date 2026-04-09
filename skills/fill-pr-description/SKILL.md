---
name: fill-pr-description
description: >-
  Drafts concise, technical pull request descriptions as GitHub Flavored Markdown
  (copy-paste ready) from commits, diffs, and repository templates. Fills
  Developer Verification Checklists accurately when present. Use when opening a
  PR, writing a PR body, filling .github/pull_request_template, or summarizing
  branch changes for review. Aligns template Type of Change with commit TYPE.
---

# Fill Pull Request Description

## When to apply

Use this workflow whenever the user needs a PR description (new PR, revise body, or paste-ready markdown).

## Inputs to gather (in order)

1. **Repository template (required path check)**  
   - If `.github/pull_request_template.md` exists, treat it as the primary structure.  
   - Also check `.github/PULL_REQUEST_TEMPLATE/*.md` (multiple templates); if several exist, pick the one that matches the change or ask which applies.  
   - If no template exists, use the **fallback skeleton** below.

2. **Commit context**  
   - Latest commit message(s) on the branch (`git log` / range against base).  
   - Prefer conventional-commit subject lines as a signal for **type** and scope.

3. **Diff**  
   - Staged and/or full branch diff vs merge base (`git diff`, `git diff main...HEAD`, etc.).  
   - Summarize by **behavioral impact**, not file-by-file narration.

4. **Repo PR / contribution docs**  
   - Search for and respect project checklists or rules, e.g. `CONTRIBUTING.md`, `docs/` PR guides, `AGENTS.md`, `.github/` docs, or CI notes that describe pre-PR steps.  
   - Reflect applicable items in **Testing / validation** or a short **Checklist** subsection—only what is relevant to *this* change.

## Output format (required)

- Deliver the **entire PR body as GitHub Flavored Markdown**: headings (`##`), bullet lists, **task lists** (`- [ ]` / `- [x]`), and fenced code only for commands or short snippets—not a single wrapper fence around the whole description unless the user explicitly asks for that.
- The result must be **ready to copy and paste** into GitHub’s PR description field with no conversion step.
- Preserve the template’s markdown structure (including HTML comments if the template uses them).

## Output principles

- **Audience**: Engineers at mixed levels; **concise, technical, declarative** (what the code *does*, not a story). Objective and dense; no filler.
- **Nomenclature**: Match names (types, packages, flags, env vars) used in the **actual diff and surrounding code**—do not invent synonyms.
- **Brevity-first**: Short sentences; omit obvious boilerplate; no repeated ideas.
- **Summary shape**: Prefer **one concise sentence** when the PR has a single clear theme. If the PR combines several distinct concerns (e.g. dependency bump + CI + one behavioral fix), use a **short bullet list** under the summary section (typically 2–6 bullets) instead of one long sentence—one discrete outcome or theme per bullet, still declarative.
- **Priority**: Call out **breaking changes**, **security**, and **data/migration risk** before minor refactors or style.
- **Language**: Use clear, simple English: short sentences, plain vocabulary, and exact technical terms where needed. Write for mixed English proficiency—avoid idioms, wordplay, and ornate phrasing. Stay technical and direct; do not be chatty, pedantic, or academic.

## Required sections

### If `.github/pull_request_template.md` (or a chosen template) exists

- Fill every placeholder the template expects (remove unused placeholder lines where appropriate).  
- Map content as follows: **Summary** → one-sentence overview **or** a short bullet list if multi-scope (see **Output principles**); **Changes** → bullets; link **Related issue / ticket** when known from commits, branch name, or user input.

### Type of Change (checkbox lists)

When the template includes a **Type of Change** (or equivalent) section with **feat / fix / docs / …** checkboxes:

- **Match the commit message `TYPE`:** Parse the conventional-commit **TYPE** (the token after `JIRA |` / scope, e.g. `chore`, `fix`) from the commit(s) in scope. Check **`[x]`** only for option(s) that correspond to that **`TYPE`**; leave all others **`[ ]`**.
- **Single-commit PR / user scoped one commit:** The checked type **must** match that commit’s **`TYPE`**—do not check a different primary type.
- **Multiple commits with different TYPEs:** Check **each distinct `TYPE`** that appears if the template allows multiple selections; if the template implies a **single** primary type, use the **`TYPE`** of the **dominant** commit (or PR title / head commit when given) and describe mixed types in **Changes** / body—do not check a type that no commit uses.
- **Naming:** Map commit `TYPE` to the template’s labels even if wording differs slightly (e.g. commit `ci` → template “ci - changes CI pipelines…”).

### Developer Verification Checklist (and similar)

When the template includes a **Developer Verification Checklist** or any section with markdown task items (`- [ ]` / `- [x]`):

- **Set each checkbox from evidence**, not by default: use `- [x]` only when the diff, commits, stated testing, or user input supports it; use `- [ ]` when unknown or not applicable.
- Infer where reasonable (e.g. `[x]` for “docs updated” if the change is documentation-only; `[x]` for “tests added” only if tests appear in the diff or the user confirms).
- **Do not** leave every item unchecked to avoid responsibility; **do not** check items that cannot be justified (e.g. “manually tested” without a plausible signal from the user or context).
- If the user must still run a command locally (`make install-hooks`, CI, etc.), leave those items `[ ]` or add a short note on the same line only when the template allows extra text.
- Do not add information to checklist items, only check it or not.

### If no template exists (fallback skeleton)

Use this structure (omit lines with nothing to say; do not pad):

```markdown
## Summary

<One sentence, OR 2–6 bullets if the PR mixes several distinct themes—technical overview of what changed and why it matters.>

## Type of change

<Conventional-commit primary type: feat | fix | docs | style | refactor | perf | test | chore | ci | build | revert>  
<Optional: scope in parentheses if clear from commits/diff, e.g. `feat(api):`.>

## Related

<Issue / Jira / ADR: IDs or links, or "None" if truly none.>

## Changes

- <Bullet: discrete change or concern; group related items.>
- …

## Breaking changes

<Yes: what breaks, migration steps. / No.>

## Testing / validation

<Commands run, scenarios covered, or explicit "Not applicable" with reason.>
```

## Section guidelines

| Section | Content |
|--------|---------|
| **Summary** | **Single-theme PR:** one concise sentence (scope + primary outcome). **Multi-theme PR:** 2–6 bullets, one discrete outcome per line—prefer bullets over one long compound sentence. |
| **Changes** | **Bulleted list**; one bullet per logical change; sub-bullets only when it aids scanning. |
| **Type of change** | **Must match** the **`TYPE`** in the commit subject(s) (see **Type of Change (checkbox lists)**). If commits mix types, check each distinct type or only the dominant per template rules—never check a type absent from commits. |
| **Related** | Parse from `Closes #`, `Fixes JIRA-`, branch names, or user-provided links; otherwise state none. |
| **Breaking changes** | Explicit **Yes** or **No**. If yes: API/CLI/schema/behavior diff and what consumers must do. |
| **Testing / validation** | Concrete steps or test names; include security-sensitive paths (authz, secrets, validation) when touched. |

## What not to do

- Do not restate the entire diff.  
- Do not use vague claims ("improved", "enhanced") without a technical object ("cache key", "error branch", "SQL predicate").  
- Do not ignore an existing template in favor of the fallback.  
- Do not invent tickets or links.
- Do not deliver the PR body as plain prose without markdown structure when the template or fallback uses headings and lists.
- Do not mark Developer Verification Checklist items checked without evidence, or leave them all unchecked when the change clearly satisfies specific items.
- Preserve the template’s section headings, order, and every checklist line’s label text character-for-character as in the repo file.
- Do not reword, merge, split, or reorder checklist items.
- May set task-list state: - [ ] → - [x] (or leave unchecked) per evidence.
- May replace explicit placeholders (e.g. empty “PR Summary” body, OCM-XXXXX, Fixes: #) and content under headings; do not “improve” fixed boilerplate that isn’t a placeholder.
- Do not check a **Type of Change** option that **contradicts** the **`TYPE`** in the commit message(s) in scope (e.g. `fix` checked when the commit says `chore`).

## Quick reference: conventional commit types

| Type | Use when |
|------|----------|
| `feat` | New capability / API surface |
| `fix` | Bug or incorrect behavior |
| `docs` | Documentation only |
| `style` | Formatting, no semantic change |
| `refactor` | Internal change, same behavior |
| `perf` | Performance |
| `test` | Tests only |
| `chore` | Maintenance, deps, tooling |
| `ci` | CI config |
| `build` | Build system / packaging |
| `revert` | Reverts a prior commit |

## Suggested commands (adapt branch/base names)

```bash
git log --oneline main..HEAD
git diff main...HEAD
```

If the default branch is not `main`, use the repo’s default or the user-specified base.
