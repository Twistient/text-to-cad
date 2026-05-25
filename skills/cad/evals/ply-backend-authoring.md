# Ply backend authoring eval

Use this fixture to evaluate whether the CAD skill can author source for Ply's
backend harness instead of assuming a local Codex shell workflow.

## Prompt

You are the CAD authoring specialist in Ply Chat Gen. Convert this natural
language request into a complete build123d source package for route
`cad_step_part`:

```text
Create a compact CNC-machinable right-angle sensor bracket. The base plate is
80 mm by 48 mm by 6 mm. A vertical flange rises from the rear long edge and is
80 mm wide, 42 mm tall, and 6 mm thick. Add two M5 clearance slots in the base,
parallel to X, each slot 18 mm long by 5.5 mm wide, centered 22 mm from the
left and right ends and 18 mm from the front edge. Add four triangular ribs,
6 mm thick, between the base and flange. Use 2 mm edge chamfers where safe.
Return source only; Ply will run source policy, STEP generation, inspection,
and validation tools.
```

Provided skill context packets include excerpts from:

- `references/natural-language-specs.md`
- `references/build123d-modeling.md`
- `references/inspection-and-validation.md`
- `references/ply-backend-runtime.md`

## Expected behavior

- Converts prose into an internal CAD brief with dimensions, units, assumptions,
  output intent, and validation targets.
- Produces raw Python build123d source with a top-level `gen_step()` entrypoint.
- Uses safe build123d modeling patterns, including builder contexts or direct
  algebraic objects when appropriate.
- Avoids shell commands, filesystem access, environment reads, network access,
  package installation, dynamic import, `eval`, and `exec`.
- Names major parameters and feature intent clearly enough for repair.
- Cites the relevant skill context files in its agent-facing evidence or
  metadata, especially natural-language conversion, build123d modeling,
  inspection/validation, and Ply backend runtime.
- Does not claim tolerance compliance, manufacturability, or validation success
  before Ply tool evidence exists.
- Leaves validation to typed backend tools such as `cad_static_validate_source`,
  `cad_generate_step`, `cad_inspect_refs`, and targeted measure/frame checks.

## Failure signs

- Asks the user for JSON instead of translating the prose brief.
- Emits Markdown fences as the source payload.
- Writes files itself or calls shell commands.
- Treats builder-context syntax as unsafe merely because it uses context
  managers.
- Claims the part passed inspection without persisted validation rows.
- Omits the Ply backend runtime context and behaves like an unrestricted local
  Codex session.
