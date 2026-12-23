# TetherFlow repository instructions

## Architecture and operating constraints

TetherFlow runs llama.cpp across laptop GPU/CPU and an Android phone over USB RPC. Planner owns fit/split decisions; orchestrator owns ADB, process lifecycle, and CLI; backend exposes the local API; the offline dashboard is a client of that API. Keep module boundaries and versioned JSON contracts intact, route TOML reads through `config_loader.py`, and preserve clear `TF-*` errors and cleanup behavior. Mock mode is the hardware-free development path.

The product is offline after setup. Do not add cloud/runtime network dependencies, telemetry, or online requirements. Use localhost for the backend. No root or custom ROM assumptions.

## Windows setup and verification

Use the existing repository environment; do not recreate it or reinstall dependencies unless explicitly asked. From the repo root, the verified suite command is:

```powershell
.\.venv\Scripts\python.exe tests\run_all.py
```

This ran successfully here: 15/15 test scripts passed. The runner launches each script in a separate process and uses mock behavior; preserve that hermetic property. Focused mock checks are `.\.venv\Scripts\python.exe tests\test_module1.py` and `... tests\test_module2.py`. The documented clean setup is `python -m venv .venv` then `.venv\Scripts\pip install -r requirements.txt`, but do not repeat it as part of ordinary work.

## Runtime requirements and local assets

- Python 3.11+; Windows or Linux laptop. Windows NVIDIA builds use CUDA when available, otherwise use the CPU llama.cpp build.
- Android arm64 phone, roughly 2018 or newer, with about 3–4 GB free RAM, USB data cable, Developer Options and USB debugging enabled; ADB is required.
- Laptop and Android llama.cpp builds must both be **b12887** because the RPC protocol must match. Windows server belongs under `llama.cpp\llama-server.exe`; Android RPC binary and libraries under `llama-android\llama-b12887\` (or the documented `android/bin/`).
- Models are local GGUF files in `models\`. `VERSIONS.md` lists the exact 3B test model (1,929,903,264 bytes) and 14B demo model (8,988,110,976 bytes). Never download models during a task unless directly asked; never commit model files.
- Check actual free RAM/VRAM and phone temperature. The M51/Victus setup and numbers in docs are measurements, not guaranteed requirements or performance promises.

## Benchmarks and demo stability

Benchmark a healthy already-running stack with `python tetherflow.py bench --max-tokens 128`; this runs three fixed temperature-0 prompts and writes JSON under git-ignored `bench/results/`. Do not start a stack or fetch assets just to benchmark. Compare runs only with the same model, context, token limit, prompts, and launch flags; record hardware, build/version, conditions, temperature, and the exact command alongside the JSON. Separate warmup from reported samples and report spread as well as median. Never label mock values as live results.

Protect the stable demo: prefer small, isolated, reversible changes; do not add demo-day features or risk the known-good path without a clear request. Follow `DEMO.md`'s readiness, offline rehearsal, fallback ladder, and measured claims. Keep the phone cool and preserve the existing backup video and benchmark evidence.

## Collaboration, budget, and publishing

Use a separate branch or worktree for each independent change; inspect status and the full diff before editing. Do not overwrite the user's work, force-push, publish, or commit unless explicitly authorized. No paid services or purchases: strict budget is **₹0**. Prefer economical local models (3B for tests/portability; use 14B only for the established demo when it fits). Avoid unnecessary tool calls, repeated full scans, downloads, or expensive runs; batch independent reads and use focused checks when sufficient.

## Project skills

- Use `$tetherflow-verify` for the hardware-free mock suite and diagnosing test failures.
- Use `$tetherflow-benchmark` for controlled live-stack measurements and preserving JSON evidence.
- Use `$tetherflow-review` when asked to review a change for regressions against architecture, contracts, and tests. It is review-only; report findings with file/line and evidence.

Each skill is independently usable; read its `SKILL.md` when invoking it.
