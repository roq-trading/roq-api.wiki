# Benchmarking

Using Google's [benchmark](https://github.com/google/benchmark) library.

It is an _optional_ step to compile the benchmarks.

For each project, the benchmark suite contains tests for approximating the run-time costs of various _relevant_ operations. Thus, the suite is not comprehensive.

## Automake
Add `--enable-benchmark` when configuring your project, e.g. `./configure --enable-benchmark`

## CMake
TODO

