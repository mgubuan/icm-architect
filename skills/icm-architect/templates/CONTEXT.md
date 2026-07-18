# {Workspace name} — workspace contract

{One-sentence description of the flow.}

| Stage | Job | Working input | Output | Human check |
|---|---|---|---|---|
| `01_{name}` | {single job} | {source} | `output/{file}` | {concrete check} |
| `02_{name}` | {single job} | 01 output | `output/{file}` | {concrete check} |
| `03_{name}` | {single job} | 02 output | `output/{file}` | {concrete check} |

Factory: `_shared/` contains stable rules and references. Product: each stage's `output/` contains current-run artifacts. Status is derived from what exists in these output folders.
