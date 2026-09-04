# Claims and Evidence Policy

Status: active repair baseline, 2026-09-04

This document prevents implementation, benchmark, simulation, provenance, or documentation evidence from being silently promoted into broader claims.

## Core rules

1. Capability is not authority.
2. A passing local test is evidence for the tested artifact and environment only.
3. A benchmark result is scoped to its exact model, dataset, workload, hardware, software stack, command, seed/configuration, and commit.
4. Storage reduction and execution speed are separate measurements. A storage ratio must not be described as a latency ratio.
5. A size-only or skipped-quality run provides no evidence about accuracy, perplexity, or throughput.
6. Simulation is not physical hardware qualification.
7. A checksum or signature establishes an integrity/provenance property, not semantic correctness.
8. A mirror, fork, or copied namespace does not inherit evidence merely because code or documentation is similar.
9. Independent reproduction must be explicitly identified as independent; same-team reruns are not independent validation.
10. Missing evidence produces `NOT ESTABLISHED`, not an inferred pass.

## Minimum benchmark receipt

Every performance or quality claim intended for external use should retain:

- exact repository and commit SHA;
- dirty/clean working-tree state;
- benchmark script and full command;
- model/checkpoint identifier and immutable revision when available;
- dataset and split/revision;
- hardware model, CPU ISA/GPU, RAM/VRAM;
- OS, kernel, compiler, Python, PyTorch and relevant runtime versions;
- build flags and environment variables that affect execution;
- seed and warm-up/measurement protocol;
- raw machine-readable output;
- units, sample count, aggregation method, and uncertainty where applicable;
- baseline definition;
- limitations, skipped measurements, and failures.

## Current repository claim boundary

The checked documentation contains reproducible benchmark procedures and some observed, configuration-specific measurements. It also states that Phi-3 PTQ perplexity and short QAT validation remain pending in the documented CPU path. Therefore claims such as a universal `2-4x` CPU speedup, `15-22x` latency improvement, or `<10%` perplexity degradation are not repository-wide established facts unless a specific raw receipt is attached that supports them.

## Promotion language

Use:

- `implemented` when code exists;
- `locally tested` when the exact artifact has a local receipt;
- `reproduced` only when the reproduction conditions are stated;
- `independently reproduced` only with an identifiable independent witness and artifact binding;
- `hardware validated` only after physical hardware evidence exists.

Do not use `verified`, `validated`, `production-ready`, `safe`, `faster`, or similar unqualified language when the evidence is narrower than the statement.
