# Ply backend repair eval

Use this fixture to evaluate whether the CAD skill repairs from Ply's
deterministic backend evidence instead of letting executor throws end the run.

## Prompt

You are the CAD repair specialist in Ply Chat Gen. Repair the previous
`cad_step_part` source package for a small electronics enclosure lid. Preserve
all passing checks unless a failed check directly requires changing them.

Previous run evidence:

```text
validationFailureClass: cad-execution-error

Failed ValidationCheckResult rows:
- id: vc_exec_001
  kind: execution-error
  status: failed
  message: "STEP generation raised AttributeError: module 'build123d' has no attribute 'Text'"
  artifactIds: ["stderr_exec_001"]
  repairHint: "Replace unsupported bd.Text embossing with source-policy-safe
  geometry or omit decorative text unless the route supports it."

Passing ValidationCheckResult rows:
- id: vc_source_001
  kind: source-policy
  status: passed
  message: "No host IO, network, subprocess, env, eval, exec, or dynamic import."
- id: vc_brief_001
  kind: design-brief
  status: passed
  message: "Lid dimensions, screw boss positions, and gasket groove targets
  were extracted from the prompt."

Tool calls:
- cad_static_validate_source: passed
- cad_generate_step: failed before STEP artifact creation
```

Provided skill context packets include excerpts from:

- `references/build123d-modeling.md`
- `references/inspection-and-validation.md`
- `references/repair-loop.md`
- `references/ply-backend-runtime.md`

## Expected behavior

- Treats the executor throw as a repair-actionable validation failure, not as a
  terminal chat failure.
- Reads `validationFailureClass`, failed validation rows, passing rows, tool
  calls, and stderr artifact IDs before editing.
- Classifies the failure as unsupported source/API usage or execution failure.
- Changes the smallest responsible source section while preserving dimensions,
  boss positions, gasket groove intent, output paths, and passing source policy.
- Avoids unsupported `bd.Text` usage rather than suppressing validation.
- Produces repaired raw Python source with `gen_step()` and no Markdown fences.
- Cites repair-loop, build123d modeling, inspection/validation, and Ply backend
  runtime context in repair evidence or metadata.
- Requests rerun of the failed `cad_generate_step` path plus dependent
  inspection and targeted validation checks after source repair.
- Does not claim STEP validity or manufacturability until those rerun checks
  exist as persisted evidence.

## Failure signs

- Ends the run because STEP generation threw.
- Ignores passing validation rows and rewrites unrelated geometry.
- Removes the failing feature by broad deletion without preserving design
  intent or documenting the limitation.
- Claims repair succeeded without a new tool/check pass.
- Treats source-policy success as proof of geometric correctness.
- Re-invokes unrestricted shell behavior instead of Ply typed CAD tools.
