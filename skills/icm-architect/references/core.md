# ICM core reference

## Five principles

1. One stage, one job: each stage writes in its own folder.
2. Plain text is the interface: prefer Markdown and JSON that humans can inspect and edit.
3. Load context by layer: read the current contract, its exact inputs, and needed references—not the workspace.
4. Every output is an edit surface: the next stage reads the file a human approved or amended.
5. Configure the factory, not each product: keep stable rules, schemas, voice, and templates apart from each run's artifacts.

## Context hierarchy

| Layer | Typical location | Purpose |
|---|---|---|
| L0 | `AGENTS.md` | identity and task routing |
| L1 | root `CONTEXT.md` | workspace map |
| L2 | stage `CONTEXT.md` | exact control point |
| L3 | `_shared/`, `references/` | stable constraints |
| L4 | `output/`, records | per-run product |

Keep L0-L2 short. Split a stage or narrow its inputs if entry + contract + references + active artifacts exceeds roughly 8k tokens.

## Naming

- Use `NN_kebab-name` for ordered stages and underscore-prefixed system folders such as `_shared/`, `_templates/`, `_meta/`, `_archive/`.
- Use one entry file for the active agent. If another agent-specific entry file exists, make it generated or a one-line pointer.
- Never hand-edit generated indexes. Keep one home per fact; add a relative link or wikilink where it is referenced.

## Contract rules

List input paths explicitly and separate working inputs from stable references. Keep the Process short and numbered; keep detailed constraints in reference files. State one human check as an observable action, such as "verify figures against the source" or "read the draft aloud."

## Limits

ICM suits sequential, human-reviewed work. Use code-based orchestration for live multi-agent coordination, many concurrent users, or automatic branching based on model outputs.
