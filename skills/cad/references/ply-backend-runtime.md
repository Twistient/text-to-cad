# Ply backend runtime

Read this file when the CAD skill is used inside Ply Chat Gen or another
backend harness that resolves skill context and executes CAD tools on behalf of
an agent. This reference explains the backend assumptions; it is not a
replacement for `build123d-modeling.md`, `step-generation.md`,
`inspection-and-validation.md`, or `repair-loop.md`.

## Runtime model

Ply does not rely on a local Codex session to interpret this skill directory.
The application owns the harness:

- app-owned run state, queues, artifacts, validation rows, repair attempts, and
  evidence packs
- OpenAI Agents SDK orchestration with CAD-specialist stages
- deterministic skill context resolution by route and stage
- typed CAD tool wrappers instead of a broad shell surface
- Docker CAD execution with network disabled and bounded resources
- source policy checks before STEP generation
- deterministic geometry validation after generation

The model receives a `SkillContextPacket`, not unrestricted repository access.
The packet identifies selected skill files, excerpts, hashes, allowed tool
names, route limitations, and the skill source commit. Authoring and repair
outputs should cite the packet files that shaped the source.

## Supported first routes

The first backend-supported routes are:

- `cad_step_part`
- `cad_step_assembly`

Other routes can be documented in this repository but should stay blocked in
Ply until they have source, execution, validation, artifact, UI, and eval
contracts. A blocked route should produce a limitation, not a weak executable
path.

## Typed tool surface

Ply wraps approved skill scripts as typed tools:

```text
cad_static_validate_source
cad_generate_step
cad_inspect_refs
cad_measure_between_refs
cad_check_mate_delta
cad_check_frame
cad_diff_artifacts
cad_export_evidence_pack
```

Each tool call should produce structured evidence: command, status, stage,
attempt, stdout/stderr artifact IDs when available, parsed result summaries,
validation result IDs, and repair hints. The model may react to tool output, but
the backend owns command execution and final acceptance.

## Source policy

Ply accepts normal build123d modeling patterns, including direct algebraic
objects, `BuildPart`, `BuildSketch`, `BuildLine`, selectors, labels, joints, and
explicit `Location` transforms, when they remain inside the policy envelope:

- raw Python source, not Markdown fences
- a top-level `gen_step()` entrypoint
- build123d imports only for CAD modeling
- no host filesystem reads/writes except backend-managed workspace outputs
- no environment or secret access
- no subprocess, shell, package installation, or network access
- no dynamic import, `eval`, `exec`, reflection escape hatches, or generated code

Source policy success only means the source is allowed to execute. It does not
prove the requested part is correct or manufacturable.

## Validation authority

Acceptance is downstream of source:

```text
source package -> STEP/B-Rep artifact -> inspect refs/facts/planes/positioning
-> targeted measure/mate/frame/diff checks -> evidence pack
```

Report only checks that actually ran or are directly supported by persisted
tool output. Do not claim tolerance compliance, DFM readiness, structural
safety, or quote readiness unless the relevant deterministic analysis exists in
the run evidence.

## Repair expectations

Repair is a structured loop, not a free-form retry:

1. Read failed validation results, source policy violations, or execution-error
   validation evidence.
2. Classify the failure.
3. Cite the repair-relevant skill context files.
4. Preserve passing dimensions, refs, feature counts, placements, and artifact
   targets unless a failed check directly requires changing them.
5. Change the smallest responsible source section.
6. Regenerate and rerun the failed checks plus dependent checks.

When source policy or STEP generation fails before a STEP exists, the backend
should still turn that failure into a repairable validation diagnostic. Do not
let an executor throw become an opaque terminal chat failure.

## Evidence checklist

A terminal Ply CAD run should be able to answer:

- which skill repo, branch, commit, and tree hash were used
- which skill files and hashes were loaded for each stage
- which skill files the author or repair cited
- which typed CAD tools ran and what artifacts they produced
- which source policy checks ran
- which validation checks passed, failed, or errored
- which failure class triggered repair
- which repair attempt changed the source and which checks reran

If evidence is missing, report the gap instead of implying that the run is
validated.
