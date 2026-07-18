# {NN}_{stage-name} — {single job}

## Inputs

- Working (this run): `../{previous-stage}/output/{file}`
- Reference (every run): `../../_shared/{rules}.md`
- Reference (every run): `references/{stage-guide}.md`

Do not load: {irrelevant stages, archives, or broad folders}.

## Process

1. Read the declared inputs.
2. Produce the artifact using the declared reference constraints.
3. Apply only the limits that belong to this stage.

## Outputs

- `{artifact}.md` → `output/`

## Human check

{One concrete action. Edit the output in place; the next stage reads the edited file.}
