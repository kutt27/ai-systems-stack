## Repository Structure

```text
ai-systems-stack/
├── docs/
├── experiments/
├── kernels/          ← C kernel work
├── runtime/          ← Rust graph/autograd work
├── compiler/         ← IR and MLIR study
├── benchmarks/       ← timing scripts
├── visualizations/   ← Python plots
└── notebooks/        ← written reasoning
```

Tools needed for execution: 
- `gcc/clang` clang is my preference
- `rustup`
- `python3/venv` {python -m venv .venv}
- `valgrind` - Memory inspection
- `perf` - cpu profiling
- `graphviz` - graph rendering

**Status**: Only contain the basic files for basic testing
