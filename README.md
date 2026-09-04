# t81lib — Balanced Ternary for AI & Numerics

![CI](https://github.com/ryansctt1994-sudo/t81lib/actions/workflows/ci.yml/badge.svg)
![License: MIT](https://img.shields.io/badge/license-MIT-blue)

`t81lib` is an experimental C++20/Python toolkit for balanced-ternary arithmetic, packed ternary matrix operations, quantization helpers, GGUF workflows, and ternary-aware AI research.

## Evidence status

This repository contains implemented software, tests, benchmark procedures, and configuration-specific observations. Those artifacts do **not** establish universal performance, quality, energy, hardware, security, or production-readiness claims.

The repository's claim rules are defined in [CLAIMS_AND_EVIDENCE.md](CLAIMS_AND_EVIDENCE.md). In particular:

- capability is not authority;
- passing local tests apply to the exact tested artifact/environment;
- storage ratio and execution speed are separate measurements;
- skipped quality measurements provide no evidence about accuracy or perplexity;
- simulation is not physical hardware qualification;
- checksums/signatures establish integrity or provenance properties, not semantic correctness;
- same-team reruns are not independent validation.

The current benchmark documentation records some configuration-specific measurements and explicitly states that the documented Phi-3 PTQ perplexity and short-QAT validation path remains pending. See [BENCHMARKS.md](BENCHMARKS.md). Performance and quality claims should therefore be reported only with their exact benchmark receipt rather than generalized to the library as a whole.

## Provenance note

This repository is a writable working copy in the `ryansctt1994-sudo` namespace. Related `t81dev/*` repositories also exist. Namespace alone does not establish which copy is canonical, nor does one mirror inherit another copy's evidence. For reproducibility, cite the exact repository URL and commit SHA used for every result.

## What it provides

- Balanced-ternary integer and numerical primitives.
- Packed ternary GEMM and CPU-oriented kernel experiments.
- Python bindings and NumPy/PyTorch helpers.
- PTQ/QAT research workflows.
- Ternary/GGUF conversion and dequantization tooling.
- Benchmark and hardware-simulation support.

It is not a drop-in replacement for PyTorch or NumPy, and it should not be treated as a validated hardware platform or production inference guarantee.

## Quick start — C++

```bash
git clone https://github.com/ryansctt1994-sudo/t81lib.git
cd t81lib
cmake -S . -B build -DT81LIB_BUILD_TESTS=ON
cmake --build build -j
ctest --test-dir build --output-on-failure
```

Minimal example:

```cpp
#include <t81/t81lib.hpp>

int main() {
  using t81::Int;
  Int sum = Int::from_int(1) + Int::from_int(2);
  return (sum == Int::from_int(3)) ? 0 : 1;
}
```

## Quick start — Python / Torch

Use an isolated environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install ".[torch]"
```

Example:

```python
import t81 as t8

tensor = t8.torch.TernaryTensor.from_float(weight, threshold=0.45)
output = tensor.matmul_input(input_tensor, bias=bias)
```

Do not infer a speedup from this example. Measure the relevant baseline and ternary path on the target machine using the procedures in [BENCHMARKS.md](BENCHMARKS.md).

For CLI-oriented installation from a checked-out repository:

```bash
pipx install --python python3 .
pipx inject t81lib torch transformers accelerate datasets safetensors
```

## CLI and GGUF workflows

The project exposes `t81 convert`, `t81 gguf`, `t81 info`, and `t81-qat`, with legacy aliases retained where documented. See:

- [docs/references/cli-usage.md](docs/references/cli-usage.md)
- [docs/python-install.md](docs/python-install.md)
- [docs/python-api.md](docs/python-api.md)
- [docs/torch.md](docs/torch.md)
- [examples/README.md](examples/README.md)

For large-model workflows, treat model files as untrusted input and retain exact model revisions, commands, runtime versions, and resource measurements in the benchmark receipt.

## Benchmarks

[ BENCHMARKS.md ](BENCHMARKS.md) contains the benchmark matrix and currently documented observations. The document includes, among other items, a size-only ViT run and a Phi-3 GGUF CPU observation. It also marks some Phi-3 PTQ-perplexity/QAT work as pending. A size-only result must not be converted into a quality or latency claim.

For local C++ benchmark builds:

```bash
cmake -S . -B build -DT81LIB_BUILD_BENCH=ON -DT81LIB_USE_GOOGLE_BENCH=ON
cmake --build build -j
./build/bench/*
```

External reporting should attach the raw result artifact plus the exact commit, model/dataset revision, hardware, OS, compiler/runtime versions, build flags, command, seed/configuration, baseline definition, and skipped measurements. The minimum receipt is specified in [CLAIMS_AND_EVIDENCE.md](CLAIMS_AND_EVIDENCE.md).

## Hardware and accelerator boundary

Optional SIMD/CUDA/ROCm paths and hardware-oriented material are experimental engineering surfaces. Software tests, RTL simulation, or energy models do not establish FPGA/ASIC behavior, power, timing closure, reliability, or safety. Physical qualification requires separate hardware evidence.

## Security

See [SECURITY.md](SECURITY.md). In particular, GGUF/model parsing, FFI, SIMD, CUDA, ROCm, and serialized artifacts should be treated as untrusted-input boundaries. Passing functional tests is not a security assessment.

## Documentation

- [docs/index.md](docs/index.md) — documentation portal
- [docs/api-overview.md](docs/api-overview.md) — API overview
- [docs/t81lib-spec-v0.1.0.md](docs/t81lib-spec-v0.1.0.md) — current documented specification
- [ARCHITECTURE.md](ARCHITECTURE.md) — architecture notes
- [docs/quantization-hardening.md](docs/quantization-hardening.md) — quantization hardening work
- [CHANGELOG.md](CHANGELOG.md) — change history
- [CONTRIBUTING.md](CONTRIBUTING.md) — contribution guidance

## Release discipline

Before describing a release as `verified`, `validated`, `production-ready`, `safe`, `faster`, or `hardware validated`, bind the statement to evidence strong enough for that wording. Independent reproduction must be explicitly identified and artifact-bound; otherwise use narrower terms such as `implemented`, `locally tested`, or `observed in benchmark X`.

## License

MIT. See [LICENSE](LICENSE).
