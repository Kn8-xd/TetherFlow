---
name: tetherflow-benchmark
description: Capture comparable TetherFlow generation measurements and preserve the CLI's JSON benchmark evidence.
---

# Benchmark TetherFlow

`bench` measures an already-running stack; it does not start one. Check `python tetherflow.py status` first. If no healthy stack is running, stop and report that prerequisite rather than starting a model or downloading files. Run:

```powershell
python tetherflow.py bench --max-tokens 128
```

The CLI uses three fixed temperature-0 prompts and writes `bench/results/bench-<timestamp>.json` with model, mode, speculative-decoding state, per-prompt token rate/TTFT/tokens/time, median token rate, and available phone RSS/temperature. Results are git-ignored; preserve or copy the JSON to the user-designated evidence location when requested.

For a comparison, keep the exact model, context, token limit, prompts, and other launch flags the same; compare split and laptop-only runs only when both fit safely. Record the command and date, hardware, llama.cpp version, context and launch flags, and relevant background load/phone temperature alongside the JSON. Repeat runs under similar conditions and report the measured median and spread; never present mock metrics as device performance or infer speed from a different setup.
