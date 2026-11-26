# Manzil — Work Plan

Status values: `todo` · `in progress (Name)` · `done` · `blocked (reason)`.
Before starting a task, set it to `in progress (Name)` and push. When finished, set it to `done`, note the evidence (commit, result file), and push. See `CLAUDE.md`.

## Current stage

Planning is finished (10 Nov 2026). **Phase 0 done. Phases 1–5 done; vision V.1–V.5 done (V.6 deferred).** Laptop demo check done 14 Nov (140 tests pass on the laptop, dashboard runs). Task 3.7 (corridor v2) done 14 Nov in the cloud: route-index bug fixed + 5 s emergency min-green truncation; Phase 3 corridor results and Phase 5 screenshots rerun. Report tasks 6.1–6.4 and the full template review (6.4b) done 15 Nov: report builds clean, 149 pages, dated 22 Nov 2026; edit guide in context §50.18. Next: team review of the PDF (FYP-II plan stays without owner names for now), then 6.5 demo script + presentation (done 15 Nov). **FYP-II (Phase 7):** W1–W5 done in the cloud 15–16 Nov and merged (context §50.23–50.27); PLAN/context updated from their notes 26 Nov. Open: W6 (can start), two team decisions and two team checks (see Open items); laptop test run of the merged `main` not yet done. Coding phases 1–5 mostly run as Claude Code cloud sessions (claude.ai/code), with Ibrahim checking from the phone app. The vision track (V) can run in parallel at any time after Phase 0 step 0.4.

## Deliverable III requirements (from the university)

- Chapters 1–6 updated, with supervisor feedback incorporated (D2 feedback was positive; main demand is working code)
- Chapter 7: Implementation and Test Cases
- Chapter 9: Experimental Results and Discussion
- Chapter 10: Conclusion and Future Work, including a mandatory FYP-2 plan

## Decisions

| # | Decision |
|---|---|
| 1 | No fixed date to plan around. Target is real coding + real model training + visible output for evaluators. |
| 2 | Train both models: YOLO vision as a parallel track; DQN signal control after SUMO + baselines. |
| 3 | GPU training on Kaggle, driven through the Kaggle API/CLI. |
| 4 | Ibrahim + Claude do most of the work; teammates also use Claude from this same repo plan. |
| 5 | `CLAUDE.md` + `PLAN.md` coordinate all sessions; Claude commits and pushes automatically after each work session. |
| 6 | D2 feedback was positive; main demand is working code at the next evaluation. Chapters 1–6 only need a light update to match the real implementation. |
| 7 | Start fresh around SUMO. The old prototype is archived in `archive/prototype_v0/` and not built on. |
| 8 | Network: synthetic 3×3 SUMO grid first, then a Lahore OSM area (10–20 signals + hospital). All code must read the network from the SUMO files (network-agnostic). **Lahore area/hospital: open, to decide later.** |
| 9 | Video: train on UA-DETRAC; test also on 2–3 own Lahore clips. Labelling is AI pre-labelled + human-corrected; test labels must be human-verified; local clips can use manual line-crossing counts. |
| 10 | YOLO classes for FYP-1: car, bus, truck, motorcycle. Rickshaw is added in FYP-2 with labelled Lahore footage. |
| 11 | The ambulance obeys red lights; only the Manzil corridor speeds it up (measured as corridor off vs on). SUMO's run-the-reds mode is an optional later upper-bound comparison. |
| 12 | FYP-1 scope = balanced option: grid + fixed/adaptive/DQN + comparison + ambulance routing/rerouting + corridor + YOLO track + simple dashboard. Lahore map, full dashboard/DB, full 10-seed protocol, rickshaw, and video→SUMO go to FYP-2. |

## Defaults chosen without a separate question (change if needed)

- Language: Python 3.10+ for everything except the dashboard frontend (React + TypeScript). Backend API: FastAPI.
- SUMO via TraCI during development; `libsumo` (faster, same API) for training and batch runs.
- One `SimulationAdapter` is the only code that steps SUMO or changes signals (D2 rule). Every controller goes through one safety filter (min green, yellow, all-red).
- Results stored as files first (CSV/JSON per run + manifest). A database (SQLite/PostgreSQL behind one interface) comes in FYP-2.
- YOLO: Ultralytics (YOLOv8 or YOLO11, small variant), with ByteTrack from the same library. The exact version is pinned when the task starts.
- Ambulance detection from video stays out of scope (not in D2). In simulation the ambulance is spawned deliberately.
- Large files (datasets, videos, weights) stay out of git; they go to Kaggle datasets, with the link and checksum recorded here.

## Planned repository layout

```
manzil/                 Python package (the new system)
  sim/                  SimulationAdapter (TraCI/libsumo), snapshots, metrics
  control/              fixed, pressure-adaptive, DQN controllers + safety filter
  routing/              graph from .net.xml, edge costs (Eq 5.4), Dijkstra/A*, rerouting (Alg 1)
  corridor/             corridor state machine (Alg 2)
  experiments/          run config, runner, batch comparisons, manifests
  perception/           YOLO + tracker + counting pipeline
  api/                  FastAPI service for the dashboard
scenarios/grid3x3/      SUMO network, demand files, configs (later: scenarios/lahore_<area>/)
dashboard/              React + TypeScript frontend
kaggle/                 Kaggle notebooks/scripts + kernel-metadata.json
tests/                  unit + invariant + small-SUMO integration tests
results/                small result summaries/plots kept in git (raw bulk outputs ignored)
```

## Phases and tasks

### Phase 0 — Setup
| ID | Task | Status | Done when |
|---|---|---|---|
| 0.1 | Install SUMO on Ibrahim's laptop, set `SUMO_HOME`, check `sumo`, `sumo-gui`, `netgenerate` | done: SUMO 1.28.0 via pip `eclipse-sumo` in `.venv`; `SUMO_HOME` set (user env); 3×3 grid smoke test ran with 9 TLS | `sumo --version` works |
| 0.2 | Create the `manzil/` Python project (pyproject, pinned deps, lint/format, pytest) | done: `pyproject.toml`, `manzil/` skeleton, `manzil/sumo_env.py`, `tests/test_setup.py` (4 passed), ruff clean | `pytest` runs green on an empty test |
| 0.3 | Write setup instructions in `README.md` so a teammate's machine can reproduce the setup | done (Windows steps verified; `scripts/cloud_setup.sh` verified on Linux in the first cloud session, 9 Nov, after fixing a non-fatal pip upgrade) | A fresh clone can follow the steps |
| 0.4 | Kaggle: account with phone verification, `kaggle.json` placed by the user, `pip install kaggle`, test `kaggle kernels list` | done (12 Nov): new-style API token (no kaggle.json any more) on laptop (`~/.kaggle/access_token`, CLI 2.2.5 on Python 3.13) and in the cloud environment (`KAGGLE_API_TOKEN`); test kernel `kaggle/gpu_test` ran with 2× Tesla T4 + internet | CLI works |
| 0.5 | Claude Code cloud: install the Claude GitHub app on `alimahoon1/fyp-kaam` (repo owner Ali may need to approve), create a claude.ai/code environment with setup script `bash scripts/cloud_setup.sh`, install the Claude phone app with notifications; first cloud task verifies the setup | done: cloud session ran `pytest` green (9 Nov). Environment setup script corrected to `cd fyp-kaam` first, because it runs from the folder above the repo | A cloud session runs `pytest` green |

### Phase 1 — SUMO foundation (grid + fixed-time)
| ID | Task | Status | Done when |
|---|---|---|---|
| 1.1 | Generate the 3×3 grid (`netgenerate`) with signalised junctions; inspect in `sumo-gui` | done (cloud, 9 Nov): `manzil/scenarios/grid.py` → `scenarios/grid3x3/grid3x3.net.xml` + `network.json`; 9 TLS, 4-arm junctions, checked headless by `tests/test_grid.py`. A `sumo-gui` look on the laptop is still worth doing (command in `scenarios/grid3x3/README.md`) | Network opens; 9 traffic lights |
| 1.2 | Demand profiles: light, medium, heavy, uneven (seeded `randomTrips`/flows) | done (cloud, 9 Nov): `manzil/scenarios/demand.py` (own seeded Poisson generator + `duarouter`, used instead of `randomTrips`), `manzil/scenarios/check.py`; all 4 profiles × seeds 0–4 gridlock-free with default signals → `results/phase1/demand_check.json` | Each profile runs without gridlock in light |
| 1.3 | `SimulationAdapter`: start/step/stop, subscriptions, read lanes/signals, apply phases (sole owner) | done (cloud, 9 Nov): `manzil/sim/adapter.py` (libsumo + traci backends, lane/TLS/sim subscriptions → `TrafficSnapshot`, only module importing TraCI, enforced by `tests/test_adapter.py`), contracts in `manzil/sim/contracts.py` | Integration test steps SUMO and reads state |
| 1.4 | Network reader: junctions, TLS programs, phases, lanes, connections from `.net.xml` (network-agnostic) | done (cloud, 9 Nov): `manzil/sim/network.py`: links, approaches, green phases, foe/yield matrices from `.net.xml`; conflict check; tested on the 3×3 grid and a generated 4×4 grid | Works on the grid with no hard-coded IDs |
| 1.5 | Safety filter: min green, yellow, all-red; requested vs applied record | done (cloud, 9 Nov): `manzil/control/safety.py`: `SafetyFilter` (min green 10 s, yellow 3 s, all-red 2 s; `AppliedControl` requested vs applied) + independent `SafetyMonitor`; a random controller over 5,000 steps and in real SUMO produced 0 violations (`tests/test_safety.py`) | Invariant test: no conflicting greens ever applied |
| 1.6 | Fixed-time controller (declared cycle per junction) | done (cloud, 9 Nov): `manzil/control/fixed_time.py` + `scenarios/grid3x3/signals.json`; plans tuned per profile on dev seeds 100–101; full 900 + 3,600 s runs for all 4 profiles, seed 0 → `results/phase1/fixed_time_seed0.json` | Runs a full scenario |
| 1.7 | Metrics + run manifest: waiting time, queue mean/max, throughput, travel time, phase changes; config, seed, versions | done (cloud, 9 Nov): `manzil/experiments/runner.py` + `metrics.py`: run folder with `manifest.json` (config, seed, versions, git commit, checksums, termination) and `metrics.json` (metric version 1), time series, signal events, applied controls | One run produces a manifest + metrics files |
| 1.8 | Reproducibility check: same seed gives the same metrics | done (cloud, 9 Nov): `tests/test_runner.py`: same seed → identical metrics (also libsumo vs traci); a full-length heavy rerun was also identical | Test passes |

### Phase 2 — Rule-adaptive control + first comparison
| ID | Task | Status | Done when |
|---|---|---|---|
| 2.1 | Pressure-based adaptive controller (Eq 5.2: pressure + wait term, min/max green, max-red promotion) | done (cloud, 10 Nov): `manzil/control/adaptive.py` (Eq 5.2, min/max green, max-red promotion, hysteresis, min hold; scores in every request); one parameter set frozen after 60 dev-seed settings → `results/phase2/adaptive_tuning_dev_seeds.csv` | Runs; explanation fields recorded |
| 2.2 | Batch runner: controller × demand × seeds (FYP-1: about 3–5 seeds, shorter runs) | done (cloud, 10 Nov): `manzil/experiments/batch.py`: parallel arms × profiles × seeds → `results.csv`, FR-18 compatibility check; 60 full runs take about 100 s on 4 cores | One command produces a results table |
| 2.3 | First comparison: fixed vs adaptive, with plots | done (cloud, 10 Nov): `manzil/experiments/compare.py`; fixed (tuned) vs fixed (one plan) vs adaptive, seeds 0–4, 900 + 3,600 s → `results/phase2/comparison/` (`summary.md`, `comparison.png`) | Results + plots in `results/` |

### Phase 3 — Ambulance routing, rerouting, green corridor
| ID | Task | Status | Done when |
|---|---|---|---|
| 3.1 | Routing graph from SUMO legal movements; time-based edge cost (Eq 5.4) | done (cloud, 10 Nov): `manzil/routing/graph.py`: edge graph from SUMO connections (vClass emergency), Eq 5.4 costs (free flow + queue + declared signal delay + closure; reported speed limits), tests for no double counting | Unit tests on costs, no double counting |
| 3.2 | Dijkstra (reference) + A* (admissible heuristic) + no-route handling | done (cloud, 10 Nov): Dijkstra + A* with an admissible heuristic (scaled for junction interiors); A* = Dijkstra on 200 random cost sets; NO_ROUTE handled | Same cost as Dijkstra on tests |
| 3.3 | Ambulance dispatch A→B (obeys signals), route versioning | done (cloud, 10 Nov): `manzil/experiments/emergency.py`: ambulance (obeys signals) dispatched A→B with route versions; arrives in every test and experiment run | Ambulance reaches B |
| 3.4 | Road-closure incident + rerouting (Alg 1: threshold, persistence, cooldown) | done (cloud, 10 Nov): `manzil/routing/mission.py` (Algorithm 1: threshold, persistence, cooldown); a closure on the route triggers v2 and cancels obsolete priority (`tests/test_emergency.py`) | Closure triggers a new route version |
| 3.5 | Corridor state machine (Alg 2: REQUESTED → SAFE_TRANSITION → ACTIVE → PASSAGE → RECOVERY), bounded look-ahead | done (cloud, 10 Nov): `manzil/corridor/coordinator.py` (Algorithm 2: REQUESTED → SAFE_TRANSITION → ACTIVE_PRIORITY → PASSAGE → RECOVERY → IDLE, look-ahead 2, max priority 60 s, timeout, ownership through the safety filter); 0 safety violations | Invariant tests; recovery to normal control |
| 3.6 | Emergency experiments: static vs dynamic route; corridor off vs on; ordinary-traffic impact | done (cloud, 10 Nov): `results/phase3/` (static vs dynamic −53 % / −49 % ambulance time; corridor −33 % / −57 % at a cost of +3.5 % / +5.8 % network queue), see `results/phase3/README.md` | Results + plots |
| 3.7 | Corridor improvement (14 Nov, Ibrahim saw the ambulance stop at red lights in the laptop demo): measure red-light waiting of the ambulance; try earlier activation, look-ahead 3, emergency truncation of minimum green (yellow + all-red always kept), and ordinary vehicles giving way; keep only what helps on several seeds; rerun Phase 3 corridor results + Phase 5 demo | done (cloud, 14 Nov): stop-reason measurement added; **bug fixed** (after a reroute the corridor skipped the junction ahead, because SUMO's route index includes driven edges) — the main cause of the demo's red waits; kept **minimum-green truncation to 5 s for corridor requests** (yellow + all-red kept; D2 deviation recorded in context §50.15); rejected earlier activation/look-ahead 3 (small gain, +4–14 % cross-street cost) and SUMO give-way (bluelight runs reds; with reds enforced it still causes gridlocks). Phase 3 corridor heavy 313.6 → 127.8 s (v1: 133.4 s); demo 197 → 164 s; 0 safety violations, 0 red crossings → `results/phase3/corridor_v2/` | Before/after table + plots in `results/phase3/corridor_v2/`; 0 safety violations; no retraining needed (DQN state has no emergency input) |

### Phase 4 — DQN signal control
| ID | Task | Status | Done when |
|---|---|---|---|
| 4.1 | RL environment on top of `SimulationAdapter` (state, action mask, reward Eq 5.3) | done (cloud, 10 Nov): `manzil/control/rl_env.py`: shared 26-value observation, masked actions, Eq 5.3 reward; random policy safe (`tests/test_rl.py`) | Random policy runs safely through the safety filter |
| 4.2 | Parameter-sharing DQN; train on the grid (laptop CPU or Kaggle with `eclipse-sumo` + `libsumo`) | done (cloud, 10 Nov): parameter-sharing Double DQN trained 200 episodes on CPU in the cloud (17 min); `models/dqn/grid3x3/best.pt` + `training_curve.png`, `training.json` | Training curve + saved checkpoint |
| 4.3 | Evaluate the DQN vs fixed vs adaptive on held-out seeds | done (cloud, 10 Nov): `results/phase4/`: DQN −9 % to −11 % travel time vs tuned fixed-time on all profiles, 5/5 held-out seeds; longer max red (≤ 89 s, guarded by the new 90 s max-red rule in the safety filter) | Three-way results + plots |

### Phase V — Vision track (parallel)
| ID | Task | Status | Done when |
|---|---|---|---|
| V.1 | Get UA-DETRAC on Kaggle; convert to YOLO format; class mapping (car/bus/truck; van→car, others→truck, to confirm) | done (cloud, 11 Nov): `kaggle/yolo_data` kernel `manzil-yolo-data` (output = dataset, attached by `kernel_sources`); mapping confirmed (DETRAC types are only car/van/bus/others): car, van→car, bus, others→truck; 7,365 / 867 / 5,625 train/val/test frames, val split by whole sequence → `results/vision/dataset_stats.json` | Dataset version on Kaggle |
| V.2 | Add a motorcycle-containing source so motorcycles aren't forgotten | done (cloud, 11 Nov): 3,502 COCO train2017 images with motorcycles (3,202 train, 300 val), all 4 classes labelled; COCO val2017 motorcycle images (159) kept as a separate motorcycle test set | Merged dataset with 4 classes |
| V.3 | Fine-tune YOLO on Kaggle GPU via the CLI; pull back weights + metrics | done (cloud, 12 Nov): YOLO11s, 50 epochs on 2× T4 (1.8 h). UA-DETRAC test mAP50 0.799 / mAP50-95 0.586 (pretrained 0.752 / 0.530); motorcycle mAP50 0.749 (pretrained 0.761); truck recall weak (0.46). `results/vision/README.md`, `models/yolo/manzil_yolo11s_best.pt` | mAP/precision/recall on the UA-DETRAC test split |
| V.4 | Tracking (ByteTrack) + line-crossing counting + queue proxy on video | done (cloud, 12 Nov): Kaggle kernel `kaggle/yolo_track` (YOLO11s fine-tuned + ByteTrack, all 40 UA-DETRAC test sequences, 56,340 frames at 25 fps, 40–66 fps on a T4); counter + stopped-vehicle queue estimate in `manzil/perception/counting.py`; annotated 30 s video + `counts.csv` in `results/vision/tracking/` | Annotated output video + counts CSV |
| V.5 | Count error (MAE) on held-out clips | done (cloud, 12 Nov): true counts from the DETRAC track ids through the same counter; per-sequence MAE **2.60** (WAPE 12.0 %, over-count bias), car+bus+truck MAE 1.62 (WAPE 7.5 %); queue error 0.80 vehicles per frame → `results/vision/tracking/mae_table.md` | MAE table |
| V.6 | Film 1–2 Lahore clips; AI pre-label + human-verify a small test set; manual counts | deferred (12 Nov: skipped for now by Ibrahim; kept on the list; do if time allows, else FYP-2) | Local-domain accuracy + MAE |

### Phase 5 — Simple dashboard v1
| ID | Task | Status | Done when |
|---|---|---|---|
| 5.1 | FastAPI service: start/stop run, select controller, dispatch ambulance, close road, stream state | done (cloud, 12 Nov): `manzil/api/` (`app.py` FastAPI + WebSocket state stream, `live.py` step-wise live run in a worker thread using the same Algorithm 3 loop as the runner); start/stop, speed, controller fixed/adaptive/DQN, dispatch ambulance, close road; 13 tests in `tests/test_api.py` (full suite 127 passed) | API tests |
| 5.2 | React dashboard: live map from network geometry, signal states, ambulance + route + corridor status | done (cloud, 12 Nov): `dashboard/` (Vite + React 19 + TypeScript, SVG map from the `.net.xml`): signal colours per link, vehicles, queue shading, ambulance + route + corridor states, closures; screenshots of a live DQN/heavy run in `results/phase5/`; Windows steps in `README.md` | Demo-able in a browser |

### Phase 6 — Deliverable III report and demo
| ID | Task | Status | Done when |
|---|---|---|---|
| 6.1 | Light update of Chapters 1–6 to match the real implementation | done (Ibrahim + Claude, laptop, 15 Nov): D2 formatting feedback fixed (continued captions, intro text under 14 headings, no bold labels); Ch 1–6, abstract and executive summary state the implemented facts. 15 Nov (second pass), on Ibrahim's instruction: no new sections in the old chapters, little extra text, and no "changed since D2" wording; the deviation table (old 5.9), corridor v2 section (old 5.6.1), mapping table (old 6.3.6), objective table and FR status column were removed or moved to Ch 7/10; date set to 22 Nov 2026 | Compiles |
| 6.2 | Chapter 7: Implementation and Test Cases + short Ch 8 User Manual | done (Ibrahim + Claude, laptop, 15 Nov): Ch 7 = implementation per module, 13 test-case tables (TC-01..TC-13, checked against the test code), test metrics, FR traceability; Ch 8 = install, run, dispatch, close road, experiment commands, real screenshots | Compiles |
| 6.3 | Chapter 9: Experimental Results and Discussion (controllers, emergency, vision) | done (Ibrahim + Claude, laptop, 15 Nov): detection, counting/queue, controllers, routing, corridor, corridor variants, discussion and limits; corridor v2 called a development-stage estimate | Real numbers only |
| 6.4 | Chapter 10: Conclusion + FYP-2 plan | done (Ibrahim + Claude, laptop, 15 Nov): conclusion, objective status table, work completed, FYP-II plan table (8 items, Jan–May 2027, no owners yet) | Compiles |
| 6.4b | Full report review against `FYPFast` template rules and sample headings | done (Ibrahim + Claude, laptop, 15 Nov): template-format test cases, Ch 10 headings as in samples, tense and stale-statement fixes in Ch 1–6, duplicate label fixed, bibliography capitals + 4 new references, `Manzil_D3_Report/check_report.py` added; 149 pages, all checks pass (context §50.18) | Script passes |
| 6.5 | Demo script + presentation | done (Ibrahim + Claude, laptop, 15 Nov): `presentation_output/Manzil_D3_Presentation.pptx` (15 slides, speaker notes, real numbers from Ch 7–10), built by `presentation_build/d3/build_d3_deck.js`; `docs/demo_script.md`. To rehearse | Rehearsed |

### Phase 7 — FYP-II workstreams (parallel; rules in `docs/workstreams/README.md`, prompts in `docs/workstreams/PROMPTS.md`)
Each workstream edits only the paths it owns and keeps its notes in `docs/workstreams/W<n>.md`; only the coordinator (or the session merging) edits this file and the context file.

| ID | Workstream | Status | Done when |
|---|---|---|---|
| W1 | Lahore road network (OSM, cleanup, joined signals, hospital routes) | done (cloud, 15 Nov): Ichhra / WAPDA Hospital, 10 guessed signals, joined TLS supported, all controllers 0 violations; `results/fyp2/lahore_network/`, context §50.23 | Network loads, all controllers run with 0 safety violations, README with map |
| W2 | Lahore video (licensed clips only), model-assisted + Claude-reviewed labels, rickshaw/van classes, Lahore count error | done (cloud, 16 Nov): 6-class model (rickshaw, van) on 2 Lahore videos; Lahore test mAP50 0.660 (old 4-class 0.529); count MAE 2.3/segment; labels model-assisted + Claude-reviewed, **test preliminary until a team member checks it**; `results/fyp2/vision_lahore/`, context §50.24 | SOURCES.md complete, labels/weights on Kaggle with sha256, real numbers with label status |
| W3 | Full evaluation protocol (10 seeds, held-out demand), DQN training-seed variance, fairness variant, corridor v2 on new seeds | done (cloud, 16 Nov): 560 protocol runs + 120 corridor runs, 0 violations; DQN 3-seed average beats fixed-time by 8–27 % except heavy −3.8 % (CI crosses 0); fairness variant stable; `results/fyp2/protocol/`, context §50.25 | Protocol tables with CIs in `results/fyp2/protocol/` |
| W4 | Corridor completion: downstream check, recovery compensation, sublane give-way | done (cloud, 16 Nov): compensation `exit_clear` recommended (off by default); downstream check and sublane give-way rejected; 470 runs, 0 violations; `results/fyp2/corridor/`, context §50.26 | Comparison vs corridor v2 on new seeds in `results/fyp2/corridor/` |
| W5 | Dashboard v2 (G01–G05) + SQLite store + pause (FR-02), warnings (FR-16), export (FR-19) | done (cloud, 15 Nov): G01–G05 + SQLite store (1,575 runs) + pause/FR-16/export; 217 tests pass (cloud); `results/fyp2/dashboard/`, context §50.27 | Screenshots of 5 screens, API tests pass |
| W6 | Video-to-SUMO study | todo (W1 + W2 merged; can start) | Real numbers in `results/fyp2/video_sim/` |

## Session log

One line per session or cloud task, newest last: date, who/where, what changed, evidence. Every session adds its line before its final push (see `CLAUDE.md`).

| Date | Session | What changed | Evidence |
|---|---|---|---|
| 9 Nov | Ibrahim + Claude (laptop) | Phase 0 setup; cloud environment created | `tests/test_setup.py`, `scripts/cloud_setup.sh` |
| 9–10 Nov | cloud | Phases 1–4 (SUMO grid, controllers, routing, corridor, DQN) | `results/phase1`–`phase4`, context §50 |
| 11–12 Nov | cloud | Vision V.1–V.5 on Kaggle; Phase 5 dashboard (PRs #11, #12, merged) | `results/vision/`, `results/phase5/` |
| 12 Nov | Ibrahim + Claude (laptop) | Kaggle token setup; V.6 deferred; cloud told to merge its own PRs and save every figure | `CLAUDE.md`, this file |
| 14 Nov | Ibrahim + Claude (laptop) | Laptop demo check: torch installed, dashboard built, 140 tests pass; Ibrahim saw the ambulance stop at red lights → task 3.7 added; session-log rule added | this file, `CLAUDE.md`, context §50.14 |
| 14 Nov | cloud | Task 3.7 corridor v2: stop-reason diagnostics, reroute bug fix, 5 s corridor min-green truncation (D2 deviation), give-way and early activation tested and rejected; Phase 3 + Phase 5 reruns | `results/phase3/corridor_v2/`, `results/phase3/`, `results/phase5/`, context §50.15, `tests/test_corridor_v2.py` |
| 15 Nov | Ibrahim + Claude (laptop) | Reviewed task 3.7 (PR #13, merged by the cloud): results and notes checked; full suite on the laptop 147 passed | this file |
| 15 Nov | Ibrahim + Claude (laptop) | Task 6.1: Ch 1–6 updated for D3 + D2 formatting feedback fixed; report builds clean (110 pages) | context §50.16 |
| 15 Nov | Ibrahim + Claude (laptop) | Tasks 6.2–6.4: Ch 1–6 trimmed (no new sections, no change wording, date 22 Nov); Ch 7, 8, 9, 10 written after reviewing the R&D sample reports; 147 tests pass; report 142 pages, 0 errors/overfull/undefined | `Manzil_D3_Report/chapters/07–10`, context §50.17 |
| 15 Nov | Ibrahim + Claude (laptop) | Task 6.4b: full report review against FYPFast template and sample headings; fixes in Ch 1–10 and bibliography; `check_report.py` added; 149 pages, all checks pass | context §50.18, `Manzil_D3_Report/check_report.py` |
| 15 Nov | Ibrahim + Claude (laptop) | FYP-II parallel setup: workstreams W1–W6 with file ownership, merge rules, video/label rules and prompts; Phase 7 added | `docs/workstreams/`, context §50.19 |
| 15 Nov | Ibrahim + Claude (laptop) | Task 6.5: D3 slides (15) + demo script; D3 snapshot copy `fyp-kaam-D3` made outside the repo; pip cache purged (disk was full) | context §50.21 |
| 16 Nov | Ibrahim + Claude (laptop) | W2 unblocked: 2 Lahore videos (Ferozpur Road, from a friend, use allowed) checked and recorded with sha256; W2 prompt rewritten for these videos (labelling by the cloud session) | `data/lahore_video/SOURCES.md`, `docs/workstreams/PROMPTS.md`, context §50.22 |
| 15 Nov | cloud (W1) | Lahore network: Ichhra on Ferozpur Road, WAPDA Hospital; OSM extract + checksum, urban types, left-hand, signal + connectivity cleanup, joined TLS in network.py, Lahore demand, validation (18 runs, 0 safety violations) | `scenarios/lahore/`, `results/fyp2/lahore_network/`, `tests/test_w1_lahore.py` |
| 15 Nov | cloud (W5) | Dashboard v2: G01–G05, SQLite experiment store (1,575 runs imported), FR-02 pause/resume, FR-16 warnings, FR-18 comparison, FR-19 export; 21 new tests, 217 pass | `results/fyp2/dashboard/`, `manzil/store/`, `docs/workstreams/W5.md` |
| 15–16 Nov | cloud (W4) | Corridor completion: downstream check, recovery compensation, sublane give-way vs corridor v2 on seeds 10–19; 470 runs, 0 violations, 0 red crossings | `results/fyp2/corridor/`, `tests/test_w4_corridor.py` |
| 16 Nov | cloud (W3) | Full protocol on grid: seeds 20–29, 3 held-out demand patterns, DQN 3 training seeds + fairness variant (560 runs, 0 violations); corridor v2 rerun on new seeds (120 runs) | `results/fyp2/protocol/`, `models/dqn/grid3x3_{base,fair}_s*` |
| 16 Nov | cloud (W2) | Lahore frames, split by segment, model-assisted + Claude-reviewed labels (247 frames, 11,033 boxes), 6-class YOLO11s (rickshaw, van), Lahore test eval, forgetting check, line counting | `results/fyp2/vision_lahore/`, `kaggle/lahore_*/`, `manzil/perception/lahore_*.py` |
| 26 Nov | Ibrahim + Claude (laptop) | Coordinator update: W1–W5 notes applied to PLAN (rows, log, backlog, open items) and context §50.23–50.27; team decisions and checks left as open items | this file, context §50.23–50.27 |
| 26 Nov | Ibrahim + Claude (laptop) | D3 proofreading fixes (Ali, 22 Nov, made in `fyp-kaam-D3`, list in `Manzil_D3_Report/D3_REPORT_FIXES.md`) applied here; report folder renamed `Manzil_D2_Report/` → `Manzil_D3_Report/`; `build.ps1` now also writes `F26-104_Deliverable-3_Report.pdf`; 149 pages, 0 errors/overfull/undefined, check_report passes | `F26-104_Deliverable-3_Report.pdf`, context §50.28 |

## FYP-2 backlog (goes into the Chapter 10 plan)

- Lahore OSM network: built (W1, Ichhra). Still to do: retrain the DQN and tune fixed-time/adaptive on Lahore, rerun the experiments there
- Full D2 protocol: done on the grid (W3); still to run on Lahore
- Full five-screen dashboard (G01–G05) + database: done (W5, SQLite)
- Rickshaw and van classes: done on 2 videos (W2); more footage from 3–5 locations needed, van class weak
- Video-to-SUMO integration study (camera counts feeding a simulated junction)
- Optional: SUMO run-the-reds upper-bound comparison; observation-noise robustness study
- Ordinary vehicles giving way (rescue lane, sublane model): tested in W4 and rejected (13 collisions in 40 runs)

## Open items

- Decision (Ibrahim/team): make the fairness DQN (`models/dqn/grid3x3_fair_s2`) the default? Changes Phase 4/5 reference numbers (W3)
- Decision (Ibrahim/team): make corridor compensation `exit_clear` the default ("corridor v3"), with Phase 3/5 rerun? Recommended together with the Lahore rerun (W4)
- Team check: someone who knows Ichhra checks whether the 10 guessed signal positions S1–S10 are real (`results/fyp2/lahore_network/map.png`) (W1)
- Team check: a team member checks the W2 Lahore test labels; until then Lahore detection numbers are preliminary
- More Lahore footage: 3–5 more locations, 5–10 min each, fixed elevated camera (W2)
- Small fix: `ruff check .` fails on `archive/` and `kaggle/` (pre-existing); add `extend-exclude` in `pyproject.toml`
- Laptop run of the full test suite on the merged `main` (not yet done)
- Report: cite "© OpenStreetMap contributors (ODbL)" with every Lahore figure
- Chapter 8 (User Manual): decided 15 Nov to include a short one (done).
