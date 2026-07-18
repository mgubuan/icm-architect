---
name: icm-architect
description: Design ICM agent workspaces, workflows, and knowledge bases.
version: 1.0.0
author: Mark Gubuan
license: MIT
metadata:
  hermes:
    category: productivity
    tags: [icm, knowledge-management, workspace-design, agent-workflows]
---

# ICM Architect

Build workspaces where folders carry sequence, hierarchy scopes context, and files hold state. Treat routing files as a library catalog: keep them small, stable, and link-only. Keep the working content on the shelves.

Use Hermes tools appropriate to the task: use `search_files` and `read_file` to inspect an existing workspace; use `terminal` or `patch` only after a proposed structure is approved. Do not invent tool names or claim that a migration has happened before verifying it.

## Procedure

1. Choose the mode.
   - **Build:** turn a described, repeating process or body of knowledge into a new workspace.
   - **Restructure:** audit an existing folder, then propose and migrate it into an ICM workspace.
2. Identify the repeating unit: a run, several related runs, a record, knowledge itself, or an organization. Read [the form guide](references/forms.md) and select the smallest fitting form.
3. Enforce these invariants:
   - One folder has one job; ordered work uses `01_`, `02_`, and so on.
   - Root `AGENTS.md` is a short routing file (target: under 60 lines), never a content dump.
   - Each working folder has a `CONTEXT.md` that names exact working inputs, stable reference inputs, process, output paths, and one concrete human check.
   - Separate factory material (`_shared/`, rules, voice, schemas, templates) from per-run product and make every intermediate output editable.
   - Store each fact once; link rather than duplicate. Derive status from files on disk and regenerate indexes rather than hand-editing them.
4. For Build mode, ask only the questions needed to expose the structure: the repeated unit, one end-to-end run, human pause/checkpoints, stable inputs, definition of done, and collaborators' navigation needs. Scaffold only proven stages. Copy and adapt [the templates](templates/).
5. For Restructure mode, inventory without changing anything. Classify every file as **catalog**, **contract**, **factory**, **product**, or **dead**. Present a target tree plus `old path -> new path -> role` migration map, and wait for approval before moving, renaming, archiving, or deleting.
6. Run the walk test before calling the work complete: from root plus at most two reads, a cold agent can orient and route; a stage contract gives exact inputs, job, output, and human check; status is visible from outputs/frontmatter; and one stage's context is roughly 2k-8k tokens.

## Guardrails

- Prefer a saved prompt or a skill if the work is not yet repeated; do not over-architect a one-off.
- Keep human approval between meaningful stages. Do not silently delete suspected dead files; propose `_archive/` instead.
- ICM is not a fit for real-time multi-agent loops, high-concurrency serving, or automatic branching driven by model output.
- Read [the core reference](references/core.md) when writing contracts, resolving a structural dispute, or checking naming and token discipline.

## Deliverable

For a Build request, provide a concise target tree, completed root/stage contracts, and the walk-test result. For a Restructure request, provide the inventory and migration proposal first; perform changes only after approval, then report the completed moves and walk-test result.
