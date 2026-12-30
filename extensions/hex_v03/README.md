# BAAI Maritime DSS — Hexagonal Network and Continuous-Voyage Extension

**Current public baseline: v0.3.0-draft.1 / Python package 0.3.0.dev1.** This extension is maintained separately from the original shared baseline, `v0.2.0-draft.1`.

The model combines a hexagonal maritime network, continuous vessel position, speed and heading, propulsion commands and wave resistance, acceleration and turning, and replanning from arbitrary vessel states. Nine typhoon forecasts are generated from the current observation. Local decisions are selected using a mean–CVaR objective that combines initial candidate costs with long-term scenario-specific dynamic programming costs. The defaults are λ=0 and α=0.8; no weather API, AI API, or CPLEX is required.

## Documentation

| Purpose | Document |
|---|---|
| Mathematical model: states, candidates, dynamics, objective, and scenarios | [Mathematical structure](docs/CURRENT_MATHEMATICAL_STRUCTURE_KO.md) |
| Algorithm equations, lower-bound proof, optimality scope, and defaults by problem type | [Algorithm specification](docs/VERSION_SPEC.md) |
| Differences from the rectangular-grid baseline and intermediate hexagonal engine | [Baseline comparison](docs/BASELINE_DIFF.md) |
| Installation, experiments, results, resuming, and AI-assisted handoff | [User guide](docs/TEAM_HEX_GUIDE.md) |
| Preserved experimental measurements and current validation scope | [Validation record](docs/RELEASE_VALIDATION.md) |
| GitHub integration, review, PR draft, and deployment notes | [Upload preparation](docs/UPLOAD_PREPARATION.md) |

No GitHub account, sign-in, or invitation is required for local installation and experiments in this public repository. See the shared [AI onboarding guide](../../docs/AI_ONBOARDING.md) and [contribution guide](../../CONTRIBUTING.md).

## Installation and validation

Use Python **3.12.x** and the exact library versions in `requirements.txt`. Run the commands from the root of the extension module. The project requires a checkout with its accompanying data and configuration; a standalone wheel is not supported as a distribution format.

```powershell
py -3.12 -m venv .venv
.venv/Scripts/python.exe -m pip install -r requirements.txt
.venv/Scripts/python.exe scripts/check_version.py
.venv/Scripts/python.exe -m unittest discover -s tests -v
.venv/Scripts/python.exe -m unittest experimental_dp.test_kernel experimental_dp.test_threaded experimental_dp.test_policy.PolicyTests -v
```

On macOS/Linux, use `.venv/bin/python`. Validation uses small problem instances; it does not automatically run an entire voyage.

## Default execution: automatic algorithm selection by problem type

```powershell
# Make one decision in a new output folder and execute up to three hours in the realized environment
.venv/Scripts/python.exe -m experimental_dp.experiment typhoon --steps 1 --output outputs/my_typhoon
# Resume the next decision using the same code, configuration, data, and policy
.venv/Scripts/python.exe -m experimental_dp.experiment typhoon --resume --steps 1 --output outputs/my_typhoon
# Complete voyage (explicitly requested only)
.venv/Scripts/python.exe -m experimental_dp.experiment calm --complete --output outputs/my_calm_voyage
# Replan from a snapshot with arbitrary time, position, speed, and heading
.venv/Scripts/python.exe -m experimental_dp.experiment typhoon --state state.json --output outputs/emergency_001
```

At each decision point, the forecasts actually generated are examined. One unique weather field uses **the original full DP with up to eight internal state-level threads**; multiple unique fields use **the new selective DP with up to nine scenario-level threads**. Selective DP is not internally parallelized. In calm conditions, nine identical forecasts are evaluated once while preserving their probability mass. A typhoon experiment also uses full DP whenever all forecasts at that decision point are identical.

The current default runner does not enforce a computational time limit. The 12-hour physical transition limit, 168-hour planning horizon, and 336-hour simulation cap remain in place. A long-running calculation can resume from completed scenarios. The initial compilation and grid/transition-table construction may take longer than subsequent runs.

The resulting `dashboard.html` provides a time slider and playback, speed-colored realized trajectories, future scenario paths, actual and forecast typhoon-impact boundaries, and candidate-specific costs. The `steps/` folder stores decisions and their realized execution; `work/` stores scenario instrumentation; `sessions/` records execution commits, environments, and hashes.

## Preserved historical execution paths

- `python -m hex_dss`: the earlier wave-height-based speed-cap hexagonal engine; no longer the default.
- `python -m hex_dss.propulsion`: the original explicit full-DP runner for the propulsion model, with its existing CLI rules and time limits.
- `python -m experimental_dp.voyage`: the historical complete-voyage runner using selective DP only, for reproducing those experiments.
- `python -m experimental_dp.experiment`: the current default runner with automatic problem-type selection, a single decision by default, and explicit resumption.

Earlier results are not reclassified as performance measurements of the new runner. Read the [complete-voyage results](docs/SELECTIVE_VOYAGE_RESULTS.md) and [decision audit](docs/VOYAGE_DECISION_AUDIT.md) alongside their historical execution sources. The original rectangular-grid baseline is preserved in the shared repository and tags.

**Model scope:** this is an educational DSS using synthetic weather and finite candidate sets with interpolated dynamic programming. It does not guarantee actual vessel safety, continuous-space global optimality, or real-time vessel control. AI-based interpretation of unstructured weather data is a future module; current forecast scenarios are generated mathematically.
