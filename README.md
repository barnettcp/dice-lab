# DiceLab

DiceLab is a multi-language dice simulation and benchmarking project.

The same core behavior is implemented in multiple languages so results can be compared fairly for learning and portfolio analysis.

## Portfolio Report

[View the interactive DiceLab benchmark report](https://barnettcp.github.io/dice-lab/)

The published report corresponds to the
[`v1.0.0` release](https://github.com/barnettcp/dice-lab/releases/tag/v1.0.0).
The benchmark results are specific to the documented hardware and software
environment, and should be interpreted as a reproducible comparison rather
than a universal ranking.

## Repository Goals

- Learn language/tooling differences through one shared problem.
- Keep implementations functionally equivalent across Python, C++, Rust, Go, and Java.
- Benchmark performance with a reproducible workflow.
- Publish analysis focused on trade-offs, not just raw speed.

## Source-of-Truth Specs

All implementations should align to the specs in [spec](spec):

- [spec/functional_spec.md](spec/functional_spec.md)
- [spec/cli_spec.md](spec/cli_spec.md)
- [spec/output_spec.md](spec/output_spec.md)
- [spec/benchmark_spec.md](spec/benchmark_spec.md)
- [spec/analysis_spec.md](spec/analysis_spec.md)

If there is ambiguity, specs take precedence over implementation details.

## Project Layout

- [implementations/python](implementations/python)
- [implementations/cpp](implementations/cpp)
- [implementations/rust](implementations/rust)
- [implementations/go](implementations/go)
- [implementations/java](implementations/java)
- [benchmarks](benchmarks)
- [shared-data](shared-data)
- [analysis](analysis)

Each implementation is expected to:

- accept the same CLI contract,
- produce equivalent simulation/statistical outputs,
- and keep output ordering deterministic.

## Build Artifacts Policy (Important)

This repo is source-first.

- Binaries/executables (for example `.exe`) are intentionally ignored in git.
- Build artifacts should be generated locally by each user, or produced inside the Docker image.
- If distributing binaries later, publish them via Releases rather than committing them to source history.

This keeps the repository clean, portable, and collaboration-friendly.

## Running the Full Pipeline with Docker (Recommended)

The [Dockerfile](Dockerfile) is a multi-stage build that compiles all five language implementations and packages them with the Python benchmark runner and analysis pipeline into a single image.  This is the easiest way to reproduce results without installing each language toolchain locally.

> **Security note:** This image is intended for local, educational use — running simulations and generating a static analysis report.  It is not hardened for production or internet-facing deployment.  Base image CVEs reported by scanners are largely upstream OS-level packages outside this project's control; rebuild periodically with `docker build --no-cache` to pick up the latest patched base images.

### Build the image

```bash
docker build -t dice-lab .
```

### Run the full pipeline

The default `CMD` runs all five languages, 10 trials per workload, across 100 batches, then produces the complete analysis outputs.  Mount the standard output directories to retrieve generated files on the host:

```bash
docker run --rm \
  -v "$(pwd)/reports:/app/reports" \
  -v "$(pwd)/shared-data:/app/shared-data" \
  -v "$(pwd)/benchmarks/results:/app/benchmarks/results" \
  dice-lab
```

On Windows (Command Prompt):

```cmd
docker run --rm ^
  -v "%cd%/reports:/app/reports" ^
  -v "%cd%/shared-data:/app/shared-data" ^
  -v "%cd%/benchmarks/results:/app/benchmarks/results" ^
  dice-lab
```

On Windows (Git Bash):

```bash
MSYS_NO_PATHCONV=1 docker run --rm \
  -v "$(pwd -W)/reports:/app/reports" \
  -v "$(pwd -W)/shared-data:/app/shared-data" \
  -v "$(pwd -W)/benchmarks/results:/app/benchmarks/results" \
  dice-lab
```

> **Git Bash note:** `MSYS_NO_PATHCONV=1` and `pwd -W` prevent Git Bash from mangling the volume mount paths into invalid host paths.

Primary outputs written to your local repo:

- `benchmarks/results/benchmark_report.json`
- `shared-data/analysis_run_table.csv`
- `shared-data/analysis_batch_table.csv`
- `shared-data/analysis_language_workload_summary.csv`
- `reports/analysis_summary.md`
- `reports/benchmark_report.html`

> These output files are `.gitignore`d by default.  Commit curated snapshots intentionally if needed.

### Overriding runs and batch counts

To run with different values than the defaults (10 runs, 100 batches), pass a custom `sh -c` command to override the image's `CMD`.  The example below runs a quick 3-trial, 5-batch smoke test:

```bash
MSYS_NO_PATHCONV=1 docker run --rm \
  -v "$(pwd -W)/reports:/app/reports" \
  -v "$(pwd -W)/shared-data:/app/shared-data" \
  -v "$(pwd -W)/benchmarks/results:/app/benchmarks/results" \
  dice-lab \
  sh -c "python benchmarks/benchmark_runner.py --languages python cpp rust go java --runs 3 --batch-runs 5 --output benchmarks/results/benchmark_report.json && python analysis/run_pipeline.py"
```

> Omit `MSYS_NO_PATHCONV=1` and use `$(pwd)` instead of `$(pwd -W)` when running from WSL or a native Linux shell.

## Running Locally (Without Docker)

Run each implementation from its own folder and follow that folder's README for exact commands:

- [implementations/python/README.md](implementations/python/README.md)
- [implementations/cpp/README.md](implementations/cpp/README.md)
- [implementations/rust/README.md](implementations/rust/README.md)
- [implementations/go/README.md](implementations/go/README.md)
- [implementations/java/README.md](implementations/java/README.md)

Keep all implementation READMEs aligned with the same CLI usage patterns.

## Benchmarking Model

- Normal CLI runs output simulation results only (`text`, `json`, `csv`).
- Timing/performance data is generated by benchmark tooling as separate artifacts.
- This separation avoids polluting benchmark timing with extra output concerns.

Current benchmark scripts live in [benchmarks](benchmarks).

### Benchmark Runner Usage

The benchmark orchestrator is [benchmarks/benchmark_runner.py](benchmarks/benchmark_runner.py).

Examples:

- Python only (default):
	- `python benchmarks/benchmark_runner.py`
- Multi-language (Python + C++ + Rust + Go + Java):
	- `python benchmarks/benchmark_runner.py --languages python cpp rust go java`

Optional controls:

- `--batch-runs <int>` for full benchmark cycle repetitions (macro `run_id`)
- `--runs <int>` for repetition count per workload
- `--sides <int>` for side count (default benchmark baseline is 6)
- `--output <path>` for report destination

### Local Build Requirements

All compiled implementations must be built before running the benchmark runner locally.  The Docker image handles this automatically.

- C++ (from `implementations/cpp`):
	- `g++ -std=c++17 -O3 -o dice-lab src/main.cpp src/Dice.cpp`
- Rust (from `implementations/rust`):
	- `cargo build --release`
- Go (from `implementations/go`):
	- `go build -o dice-lab .`
- Java (from repo root):
	- `mkdir -p implementations/java/out`
	- `javac -d implementations/java/out implementations/java/src/DiceLab.java`

Benchmark timing excludes compile time — compile separately before running.

## Analysis Model (Pandas First)

Analysis is implemented in [analysis](analysis) and follows [spec/analysis_spec.md](spec/analysis_spec.md).

The recommended entry point is the pipeline orchestrator, which runs both stages in sequence (CSV exports → HTML report):

```bash
python analysis/run_pipeline.py
```

Individual stages can also be run separately:

```bash
# Stage 1 only: build CSVs and markdown summary
python analysis/run_export.py

# Stage 2 only: build HTML report from existing CSVs
python analysis/run_pipeline.py --stage report
```

Primary outputs:

- `shared-data/analysis_run_table.csv`
- `shared-data/analysis_batch_table.csv`
- `shared-data/analysis_language_workload_summary.csv`
- `reports/analysis_summary.md`
- `reports/benchmark_report.html`

## Portfolio/Analysis Guidance

When publishing results:

- include exact commands and commit hashes,
- show raw numbers and summarized comparisons,
- and discuss ergonomics/developer experience in addition to speed.

The objective is educational, reproducible comparison—not declaring a universal "winner."