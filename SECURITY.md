# Security Policy

## Scope

`t81lib` is research and experimental systems software. It includes arithmetic, quantization, model-conversion, GGUF, CLI, and optional accelerator paths. Security claims are limited to the exact code, configuration, platform, and tests that produced the cited evidence.

## Supported versions

Until a stable v1 release is declared, security fixes are applied to the current development line. Older snapshots are not assumed to receive fixes.

## Reporting a vulnerability

Do not publish exploit details in a public issue before maintainers have had a reasonable opportunity to assess the report. Use GitHub's private vulnerability-reporting mechanism when it is enabled for this repository. If private reporting is unavailable, open a minimal issue requesting a private contact channel without including exploit details, credentials, tokens, private model data, or other secrets.

A useful report includes the affected commit SHA, platform, compiler/interpreter versions, build flags, reproduction steps, expected behavior, observed behavior, and the smallest safe proof of concept.

## Security boundaries

- Passing tests does not establish absence of vulnerabilities.
- Checksums and signatures establish integrity or provenance properties; they do not establish correctness or safety.
- Benchmark success is not a security assessment.
- Model conversion or quantization does not preserve security properties unless separately demonstrated.
- SIMD, CUDA, ROCm, file parsing, GGUF, and FFI surfaces should be treated as security-sensitive input boundaries.
- Untrusted model files and serialized artifacts must be treated as untrusted input.
- No cryptographic, safety-critical, medical, financial, or other high-assurance use is implied by this repository.

## Release gate

A release may describe a security property only when the claim is bound to an exact commit or release artifact, a reproducible test or analysis procedure, and the resulting evidence. Independent review is required before describing a property as externally validated.
