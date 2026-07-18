# ICM forms

Choose by the repeating unit of work.

| Unit | Form | Use it when |
|---|---|---|
| A run | Pipeline | The same ordered stages create a deliverable repeatedly. |
| Several related runs | Umbrella | Separate pipelines share stable brand, policy, or reference material. |
| A growing entity | Record library | People, clients, sessions, or cases accumulate over time. |
| Knowledge itself | Knowledge bundle | The product is a navigable, typed, linked body of knowledge. |
| An organization | Context map | Teams, processes, data, and handoffs must be represented as a graph. |

## Pipeline

```
workspace/
├── AGENTS.md
├── CONTEXT.md
├── stages/
│   ├── 01_research/{CONTEXT.md, output/}
│   ├── 02_draft/{CONTEXT.md, output/}
│   └── 03_review/{CONTEXT.md, output/}
├── _shared/
└── _templates/
```

Place boundaries where people naturally pause to judge the work. A stage output becomes the next stage's declared working input.

## Umbrella

Use a root routing map plus self-contained sub-pipelines. Share references at the root; do not duplicate them into each pipeline. The root catalog routes by job and stops before internal details.

## Record library

Make every record from a template, use a small index with one line per record and status, and keep a stable internal shape for records. Records may contain small pipelines or knowledge bundles.

## Knowledge bundle

Separate raw sources, the extraction factory, and the resulting bundle. Give notes useful frontmatter such as `type`, `layer`, `access_tier`, and `strength`; use links for navigation. Load essential material first, task-specific nodes next, and evidence only when needed.

## Context map

Define a closed set of node types in `_meta/schema.md` (for example team, job, process, data-asset, governance, pattern). Node frontmatter and links express ownership, inputs, outputs, frequency, value, pain, and sensitivity. Create cross-team patterns only after several independent occurrences.
