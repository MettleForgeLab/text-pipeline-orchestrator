# DataDiddler Kernel

**Status:** Active  
**Version:** v0.1.0  
**Scope:** Deterministic orchestration, schema enforcement, and run truth emission for DataDiddler  
**Layer Position:** Core execution boundary (kernel) — upstream of lenses, downstream of input corpus

---

## Purpose

The DataDiddler Kernel defines the minimal, deterministic execution surface of the DataDiddler system.

It is responsible for:

- orchestrating stage execution
- enforcing schema boundaries
- producing run truth artifacts
- coordinating external tools via explicit mappings

This repository represents the **publishable kernel boundary** — the portion of the system intended to remain stable and composable over time.

---

## Execution Flow

The kernel executes a fixed, deterministic stage sequence:

```
rake -> separator -> tagger -> packager -> renderer -> indexer

```

The first four stages build the compiled dataset. The harness then calls the mapped renderer and indexer. Supply Python scripts for all six names in `--tools`.

Each stage:

- consumes well-defined input files
- produces well-defined output files
- is executed via external tool mappings

The kernel itself does not implement stage logic — it orchestrates it.

---

## Inputs

The kernel operates on:

- an input corpus directory (`--in-dir`)
- tool mapping definitions (`--tools`)
- schema definitions (`--schema`)
- stage configuration files:
  - `--separator-config`
  - `--tagger-config`

---

## Outputs

Each run produces structured, deterministic artifacts:

- `run_manifest.json` — full run trace (inputs, tools, configs, hashes)
- `stage_status.ndjson` — stage-by-stage execution results
- `compiled/GroundedDatasetBlock.vN.json` — compiled dataset (the mapped renderer checks it against the supplied schema)

---

## Guarantees

The kernel guarantees:

- deterministic orchestration given the same inputs and tool paths
- a nonzero run status when any invoked stage fails, including downstream validation
- complete run trace via manifest and stage status
- strict separation between orchestration and stage behavior

---

## Non-Guarantees

The kernel does **not** provide:

- semantic correctness of tagging or extraction
- domain-specific logic (e.g., biology)
- rendering, indexing, or presentation layers
- evidence, diffing, or downstream policy behavior

These belong to downstream layers (lenses and consumers), not the kernel.

---

## Contract Surface

The kernel enforces structure through:

- `material_lens_system.schema.frozen.json`

This schema defines the shape of valid output and acts as the primary contract boundary.

---

## Compatibility Note

An empty `threads.ndjson` file is written during packaging.

This is a **compatibility placeholder**, not evidence of a weaver stage.

The weaver is not part of the kernel.

---

## What This Repo Is Not

This repository is not:

- a lens implementation
- a domain-specific processor
- a rendering or indexing system
- an experimental workspace
- an archive of baseline runs

It is the **minimal, forward-facing kernel surface only**.

---

## Running the bundled example

The [DataDiddler runtime](https://github.com/MettleForgeLab/text-to-artifact-runtime) supplies the frozen tools, example inputs, configurations, and a launcher for its eight-stage pipeline. This smaller harness takes its own explicit tool map and stage configurations. It writes an empty threads file for packaging and invokes the mapped renderer and indexer after compilation.

The [standalone separator example](https://github.com/MettleForgeLab/pipeline-separator-contract-reference) demonstrates input and output filenames. The kernel calls its mapped separator with `run --documents ... --text ... --config ... --out-dir ...`; the standalone example accepts `--in` and `--out-dir`.
