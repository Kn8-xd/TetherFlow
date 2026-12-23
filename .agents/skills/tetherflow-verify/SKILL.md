---
name: tetherflow-verify
description: Run and diagnose TetherFlow's hardware-free mock test suite when verifying changes to this repository.
---

# Verify TetherFlow

From the repository root, run the hermetic suite with the project environment:

```powershell
.\.venv\Scripts\python.exe tests\run_all.py
```

`tests/run_all.py` launches each of its 15 scripts in a separate process; the suite is mock-only and does not touch a live stack or phone. On another platform or without the Windows virtual environment, use `python tests/run_all.py` after installing the pinned dependencies from `requirements.txt`.

For a focused contract/mock check, run `python tests\test_module1.py`; for the planner's mock checks, use `python tests\test_module2.py`. Report the command, per-file summary, and any failures with their first actionable traceback. Do not mask failures by switching to live hardware.
