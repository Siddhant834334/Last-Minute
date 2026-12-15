# MC-GQPSO Routing Engine

MC-GQPSO is a dynamic capacitated vehicle-routing solver with time windows,
traffic-aware travel weights, emissions, guided local search, and live
warm-start updates. This repository includes NumPy and PyTorch implementations,
a FastAPI service, an interactive web dashboard, benchmark baselines, and
offline demo scenarios.

## Features

- Multi-chain Quantum-behaved Particle Swarm Optimization (QPSO)
- Dual-angle sequence and vehicle-assignment decoding
- Chaos escape, phase rescatter, and diversity control
- Guided Local Search (GLS) refinement
- BPR-based dynamic travel times and COPERT-style emissions
- Capacity and time-window feasibility penalties
- Live traffic updates through warm-start callbacks
- Blocking, asynchronous, and SSE solve endpoints
- Baseline and ablation benchmark runners

## Repository layout

```text
api/             FastAPI server and Pydantic request/response schemas
engine_numpy/    NumPy routing engine, fitness, GLS, graph, and warm-start logic
engine_torch/    Batched PyTorch implementation and CPU/CUDA device selection
baselines/       PSO, plain QPSO, GA, SA, and optional OR-Tools baselines
benchmark/       Benchmark instances, matrix runner, ablation runner, and reports
data/demo/       Bundled Bengaluru-style demo scenario
data/traffic/    Synthetic traffic schedule utilities
ui/              Leaflet and Plotly browser dashboard
tests/           Engine, API, warm-start, benchmark, and parity tests
```

## Requirements

- Python 3.10 or newer
- `pip`

The core dependencies are NumPy, NetworkX, FastAPI, Pydantic, and Uvicorn:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

PyTorch is optional. The NumPy engine does not require it; install PyTorch
separately only when using `engine_torch` or the PyTorch parity tests.

OR-Tools is optional and is required only for the `ortools` benchmark baseline:

```bash
python -m pip install ortools
```

## Run the web dashboard

Start the API and static UI from the repository root:

```bash
uvicorn api.server:app --reload
```

Open `http://127.0.0.1:8000`. The FastAPI interactive documentation is at
`http://127.0.0.1:8000/docs`.

The dashboard supports loading synthetic or bundled scenarios, editing nodes
and vehicles, running blocking solves, injecting traffic shocks, and viewing
routes and convergence.

## API examples

Health check:

```bash
curl http://127.0.0.1:8000/health
```

Load the synthetic demo request:

```bash
curl "http://127.0.0.1:8000/demo/scenario?with_events=false&T=100"
```

Load the committed Bengaluru-style demo:

```bash
curl http://127.0.0.1:8000/demo/bundled
```

A solve request can be posted directly from a demo response:

```bash
curl -X POST http://127.0.0.1:8000/solve \
  -H "Content-Type: application/json" \
  -d @request.json
```

Main endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/health` | API and in-memory job-store status |
| `GET` | `/demo/scenario` | Synthetic solve request |
| `GET` | `/demo/bundled` | Bundled Bengaluru-style solve request |
| `POST` | `/solve` | Blocking solve |
| `POST` | `/solve/async` | Start a background solve |
| `GET` | `/solve/status/{job_id}` | Poll job status |
| `GET` | `/solve/result/{job_id}` | Retrieve a completed solve |
| `GET` | `/solve/stream/{job_id}` | Stream convergence frames as SSE |
| `POST` | `/traffic/update` | Warm-start an in-flight async solve |
| `POST` | `/compare` | Compare two solve requests |
| `GET` | `/kpi/{job_id}` | Retrieve routes, totals, violations, and convergence |

Infeasible solves return HTTP 200 with `feasible=false` and violation details.
Malformed input and unknown node references return HTTP 400 or 404 responses.

## Run tests

Install the test runner if it is not already available:

```bash
python -m pip install pytest httpx
python -m pytest -q
```

The NumPy 8-node test is a hard-quality gate: at least 3 of 20 seeded runs
must reach 67.5, with a mean no greater than 71.0.

## Run benchmarks

Compare the full engine against built-in baselines:

```bash
python -m benchmark.run_baselines \
  --instances 8node,synth_25_k3 \
  --baselines qpso_plain,mc_gqpso,ga,sa,pso \
  --seeds 5 --T 300 --M 20 \
  --out benchmark_report.md
```

Include `ortools` only when OR-Tools is installed.

Run the mechanism ablation:

```bash
python -m benchmark.run_ablation \
  --instances synth_25_k3 \
  --seeds 5 --T 300 --M 20 \
  --out ablation_report.md
```

Reports use mean plus population standard deviation, best cost, runtime,
feasibility fraction, and seed count rather than best-only results.
