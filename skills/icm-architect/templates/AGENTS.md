# {Workspace name}

{One sentence describing this workspace and the outcome it produces.}

## Where things live

| Location | Purpose |
|---|---|
| `stages/` | ordered work and its contracts |
| `_shared/` | stable rules, references, and configuration |
| `_templates/` | blank starters for new work |
| `setup/` | one-time factory configuration |

## Route by task

| If | Go to | Stop when |
|---|---|---|
| starting a run | `stages/01_{name}/CONTEXT.md` | its output is human-checked |
| prior output is approved | the next stage `CONTEXT.md` | its output is human-checked |
| asked for status | scan `stages/*/output/` | report what exists |
| configuring the workspace | `setup/questionnaire.md` | answers are saved to `_shared/` |

Nothing advances until a person has reviewed the prior stage's output.
