# Test results

**Date:** 2026-12-03 · **Result:** all 416 pytest tests pass, and every check and benchmark passes (after 2 fixes, listed below).

## Environment

| | |
|---|---|
| OS / kernel | Ubuntu 24.04.5 LTS, Linux 7.0.0-42-generic, x86_64 |
| CPU / RAM | 13th Gen Intel Core i5-13450HX (16 threads), 15 GiB |
| GPU / driver | NVIDIA GeForce RTX 5050 Laptop GPU, driver 595.99.02. Not used: embeddings run on the CPU through ONNX Runtime |
| Python | 3.12.3 (project `.venv`) |
| Key packages | fastapi 0.162.0, uvicorn 0.54.0, fastembed 0.9.1, onnxruntime 1.31.1, numpy 2.5.4, markdown-it-py 4.2.0, pytest 9.2.0, httpx 0.28.1 |
| Other tools | Node.js v18.19.1 (runs the JS logic tests), curl 8.5.0 |

## Summary

Every command was run from the repo root, one at a time, each wrapped in `timeout`. The fixture runs use a scratch data folder (`DESKBRAIN_DATA=build/check-data`).

| Suite / check | Command | Passed | Failed | Skipped | Duration | Status |
|---|---|---|---|---|---|---|
| Unit + API tests | `timeout 900 .venv/bin/pytest -q -rs` | 416 | 0 | 0 | 31 s | ✅ |
| Page-render safety check | `env DESK_PATH=tests/fixtures/desk timeout 120 .venv/bin/python scripts/check_pages.py` | 6 pages | 0 | 0 | <1 s | ✅ |
| Server smoke test | `timeout 180 scripts/smoke_server.sh --desk tests/fixtures/desk` | 31 | 0 | 0 | 2 s | ✅ |
| LAN-mode smoke test | `timeout 90 scripts/smoke_lan.sh` | 11 | 0 | 0 | 1 s | ✅ |
| One-command check (all four above) | `timeout 600 scripts/check.sh` | 4/4 steps | 0 | 0 | 34 s | ✅ |
| Feature demo via the API | `timeout 300 .venv/bin/python scripts/demo.py` | 18 | 0 | 0 | 2 s | ✅ |
| Perf, sample desk | `timeout 300 .venv/bin/python scripts/perf.py tests/fixtures/desk` | all limits | 0 | 0 | <1 s | ✅ |
| Perf, real 71-page notes folder (read-only) | `timeout 600 .venv/bin/python scripts/perf.py` | all limits | 0 | 0 | 19 s | ✅ |

The Node-based tests (graph filter/layout, UI key handling and others) run inside pytest; none were skipped. Raw output is in [`docs/test-results/`](test-results/).

## Key metrics

Real notes folder: 71 pages, 825 chunks, semantic search on ([perf_real.txt](test-results/perf_real.txt)).

| Metric | Value | Limit |
|---|---|---|
| Full (cold) index | 0.096 s | — |
| Full embed (MiniLM, CPU) | 17.05 s | — |
| No-op re-index | 0.004 s | 2 s |
| Keyword query | median 0.1 ms, p95 0.2 ms | p95 1 s |
| Semantic query | median 2.1 ms, p95 2.5 ms | p95 1 s |
| Hybrid query | median 2.3 ms, p95 2.7 ms | p95 1 s |
| Ask (cited answer) | median 194.7 ms, p95 275.0 ms | — |
| Related notes | median 1.8 ms, p95 1.9 ms | — |
| Index files / `data/` total | 2.4 MB / 91.9 MB | 1536 MB |

Sample desk (6 pages, 23 chunks): hybrid p95 2.0 ms, Ask p95 5.8 ms, full embed 0.61 s ([perf.txt](test-results/perf.txt)).

Latency chart: ![Query latency](media/latency.png)

## Fixed

1. **Whole pytest run failed to start (exit code 3, 0 tests collected).**
   *Cause:* the shell had a ROS environment sourced, and its `PYTHONPATH` (`/opt/ros/jazzy/...`) leaked into the project `.venv`. pytest then auto-loaded ROS's `launch_testing` plugin, which crashed on a missing `lark` module. Any user with ROS or a similar setup sourced hits this.
   *Fix:* `scripts/check.sh` and `run.sh` now `unset PYTHONPATH` before using `.venv`, so the project always runs in its own isolated environment. If you run `.venv/bin/pytest` by hand in such a shell, use `env -u PYTHONPATH .venv/bin/pytest -q`.
2. **`tests/test_docs.py::test_readme_has_core_sections` failed (`## Install` missing).**
   *Cause:* the test was out of date, not the code. The README was deliberately restructured into intro, *System requirements* and *How to run*, so the old headings (`## Install`, `## Run`, `## Checks`, `## Status`, …) no longer exist.
   *Fix:* the test now requires the six current headings (`## System requirements`, `## How to run`, `### How it works`, `### Privacy rules`, `### Results`, `### Known limitations`), plus the same `scripts/check.sh` and `127.0.0.1:8765` checks as before. It is just as strict.

## Still failing or skipped

None.

Note (not a test failure): the README contains the *Data flow* and *Search and Ask pipeline* diagram sections twice. They should be de-duplicated by hand.
