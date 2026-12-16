# TetherFlow

> **Your laptop doesn't have enough RAM for the model. The Android phone sitting on your desk does.**

TetherFlow pools laptop compute (GPU/CPU/RAM) with an unmodified Android phone's idle RAM over a standard USB cable to run local LLMs completely offline — **no root, no custom ROM, no phone app install, and zero cloud dependency**.

Student laptops across India typically ship with 8 GB RAM and small VRAM budgets, making larger local models crash or fail to fit. Meanwhile, almost everyone has an old arm64 Android phone with 3–4 GB+ free RAM sitting idle. TetherFlow bridges both devices over USB using `llama.cpp` layer-split RPC and verifies with OS memory telemetry that the phone is genuinely holding and computing weights.

---

## Why Judges Care (Engineering & Honesty)

- **Capacity over speed (honest trade-off):** Sequential token generation is bounded by the slowest device across the split (the phone CPU). The win is running models that otherwise cannot load on memory-constrained laptops.
- **Auto laptop-only by default:** If a model fits natively on laptop GPU/CPU, TetherFlow runs at full native laptop speed and leaves the phone idle — engaging USB layer pooling only when laptop RAM is insufficient (or with `--force-split` for live proof).
- **Hard runtime proof gate:** `up` refuses to declare ready unless live `/proc/<pid>/status` `VmRSS` confirms the phone `rpc-server` process holds the expected model weight layers.
- **Built by us vs. upstream:** `llama.cpp` (`b12887`) provides inference and RPC primitives; **TetherFlow** builds the GGUF tensor memory planner, live RAM/VRAM probes, USB lifecycle orchestrator, RSS proof gate, watchdog monitoring, FastAPI control plane, and offline dashboard.

---

## Architecture

```text
+----------------------------------+         ADB USB Tunnel (:50052)         +---------------------------------+
|  Laptop (Windows / Linux)        | <=====================================> |  Android Phone (arm64, no root) |
|  - Planner: GGUF + psutil/VRAM   |   Offloaded upper layers (RPC tensors)  |  - /data/local/tmp/rpc-server   |
|  - llama-server (:8080, OpenAI)  |                                         |  - Holds & computes assigned    |
|  - FastAPI + Offline UI (:8000)  |   <-- /health, /metrics, VmRSS proof    |    model layers in phone RAM    |
+----------------------------------+                                         +---------------------------------+
```

| Layer | Responsibility |
|---|---|
| `planner/` | Parses GGUF tensor sizes, probes live laptop VRAM/RAM + phone `MemAvailable`, outputs a strict `SplitPlan` (`fits_laptop`, `fits_split`, or `does_not_fit`). |
| `orchestrator/` | Runs `doctor`, pushes phone `rpc-server` to `/data/local/tmp` if missing, sets `adb forward`, launches `llama-server`, checks first token + phone `VmRSS` proof, and cleans up via `down`. |
| `backend/` | FastAPI control plane (`127.0.0.1:8000`), streaming SSE chat proxy, 1s cached Prometheus telemetry, and single-file offline HTML dashboard (`static/index.html`). |
| `contracts/` & `mock/` | Validated Pydantic/JSON schemas (`DeviceStatus`, `SplitPlan`, `Metrics`) plus `TETHERFLOW_MOCK` hardware-free execution mode. |

---

## Measured Benchmarks (No Extrapolation)

Measured on **HP Victus (i5-13420H, RTX 4050 6 GB, 16 GB RAM)** + **Samsung Galaxy M51 (8 GB, Snapdragon 730G)** via `python tetherflow.py bench` (3 fixed prompts, temp `0`, median):

| Metric | Observed Result | Notes |
|---|---|---|
| **3B split decode (`GPU 33 + phone 3`)** | **10.95 tok/s median** | TTFT `0.43–0.94 s` |
| **Cold `up` to first token (3B)** | **14.5–16.9 s** | Full ADB push/setup + server health + proof |
| **Phone weight residency proof** | **162 MB** (`3` layers) | Reads phone `rpc-server` `VmRSS` directly |
| **Phone compute proof (`12/36` layers)** | **31.24 CPU-seconds** | Measured generating 50 tokens on Galaxy M51 |
| **Pre-flight diagnostics (`doctor`)** | **11 checks in ~3.0 s** | Parallel Python, config, ADB, ports, binary & fit gates |

---

## Quick Start & Judge Verification

**Prerequisites:** Python `3.11+`, ADB (`platform-tools/`), pinned matching `llama.cpp b12887` binaries ([VERSIONS.md](VERSIONS.md)), and an arm64 Android phone with USB Debugging enabled. *(Full step-by-step team setup: [TEAM_SETUP.md](TEAM_SETUP.md).)*

```powershell
# 1. Verify environment, binaries, ports, phone link & model fit (11 checks)
python tetherflow.py doctor

# 2. Start pooled inference (--force-split proves USB split even when model fits laptop)
python tetherflow.py up --model 3B --force-split

# 3. Run reproducible 3-prompt benchmark -> saves evidence JSON in bench/results/
python tetherflow.py bench

# 4. Clean teardown (stops server, phone daemon, adb forward, restores wake setting)
python tetherflow.py down
```

- **Dashboard UI:** Double-click `start.bat` (or open `http://127.0.0.1:8000/` when backend is running) for live layer visualization, token throughput telemetry, streaming chat, and Presenter Mode.
- **Test without hardware:** Run the hermetic test suite (`python tests/run_all.py`, 7 mock test suites) or start in mock mode (`$env:TETHERFLOW_MOCK="1"`).

---

## Repository Structure

```text
├── tetherflow.py       # Unified CLI entrypoint (up / down / status / fit / doctor / bench / models)
├── tetherflow.toml     # Single source of truth for ports, headrooms, paths & thermal guards
├── planner/            # GGUF header reader, RAM/VRAM probes & 3-way split planner
├── orchestrator/       # ADB lifecycle, port forward, process manager, watchdog & proof gate
├── backend/            # FastAPI wrapper, telemetry collector & single-file offline dashboard
├── contracts/          # Shared JSON schemas (DeviceStatus, SplitPlan, Metrics)
├── mock/               # Hardware-free mock device generators
└── tests/              # Hermetic test suite (python tests/run_all.py)
```

- **Demo script & failure fallbacks:** [DEMO.md](DEMO.md)
- **Pinned engine versions:** [VERSIONS.md](VERSIONS.md)
- **License:** [LICENSE](LICENSE) (MIT)
