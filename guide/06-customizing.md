# Customising

## init.py options

```bash
python3 scripts/init.py <target-dir> --name <ProjectName> [--prefix <prefix>] [--work-lang English] [--output-lang English] [--existing] [--git]
```

| Option | Effect |
|---|---|
| `--name` | Written into entry files, rules and skill descriptions |
| `--prefix` | Skill prefix: `tt` → `/tt-start`, `$tt-start`. Defaults to the lowercased name. Pick something short that does not clash with other skills |
| `--work-lang` | Language for collaborating with the agents |
| `--output-lang` | Language for proposals, papers and advisor material |
| `--existing` | Continue even if the target is not empty; existing files are always kept and listed for manual merging (usually README.md, .gitignore) |
| `--git` | `git init -b main` if needed, and commit the generated files |

## What to fill in by hand

- `PROJECT.md`: research question, evidence, milestones.
- `workflow/collaboration.md`: the division-of-labour table and the models each client currently uses.
- `workflow/git.md`: the confirmed remote URL and expected visibility. A repository holding original correspondence (advisor emails, meeting notes) should be private.
- `workflow/experiments.md`: the compute environment section — add scheduler and submit commands only **after they have worked**.
- `workflow/research.md`: the specialised skills actually available on each side, and when that was checked.
- `.gitignore`: uncomment large file types for your domain.

## How skills are registered on both clients

One shared body, two thin entry points:

```
workflow/skills/xx-start.md          ← the only body, shared by both
.claude/skills/xx-start/SKILL.md     ← Claude Code entry: frontmatter + "read the body"
.agents/skills/xx-start/SKILL.md     ← Codex entry: same
```

Skills the user must invoke explicitly (handoff, experiment):

- Claude Code: `disable-model-invocation: true` in the frontmatter
- Codex: `.agents/skills/xx-handoff/agents/openai.yaml` with `policy: allow_implicit_invocation: false`

`check_workflow.py` checks that entry points and bodies correspond one to one, and that the explicit-only policy is used exactly on `*-handoff` and `*-experiment`.

Clients' skill directory conventions and frontmatter fields can change between versions. On first use, run prompt J5 so each client lists the skills it actually registered, distinguishing "visible at runtime" from "present only on disk".

## Adding a skill

1. Write `workflow/skills/xx-new.md` (3–4 steps are enough; reference the rules and templates instead of repeating them).
2. Copy any existing entry directory to `.claude/skills/xx-new/` and `.agents/skills/xx-new/`, and change `name`, `description` and the body path.
3. If it should be explicit-only, configure it as above and add the suffix to `MANUAL_SUFFIXES` in `check_workflow.py`.
4. Add usage to the command table in README and to `workflow/prompts.md`, then run `python3 scripts/check_workflow.py`.

## Other clients, or only one

- **A different client**: keep `workflow/` as is, write entry files for the new client that point to `workflow/RULES.md` and `workflow/skills/*.md`, and update the client list in `check_workflow.py`.
- **Two sessions of the same client**: two-round research still works, but independence is weaker with identical models; at least use a different model tier, or give the sessions different search starting points.
- **A single client**: remove the other client's entry directories and checks; in modes 2 and 3, "the other side" becomes a fresh session of the same client.

## Changing the workflow itself

Use prompt J4: do not change rules yet; list the affected rules, skills, templates and prompts.md, propose the change and how to check it, execute after confirmation, then have the other side review. Workflow changes are tasks too, and leave records.
