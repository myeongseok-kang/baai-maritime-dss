# Maritime Routing Decision Support System (BAAI Maritime DSS)

A Python-based decision support system for maritime voyage planning and risk-aware routing under uncertain weather conditions. The project combines simulation, mathematical optimization, rolling-horizon replanning, and dynamic programming to examine navigation decisions and their cost implications.

The current public baseline is **v0.3.0-draft.1**, the hexagonal-network and continuous-voyage extension. Ongoing experiments and development build on this version. The original rectangular-grid baseline, v0.2.0-draft.1, is preserved with its code, configuration, and version tags.

## Getting started

This is a public repository. No GitHub account, sign-in, or invitation is needed to download, install, or run experiments locally. Git and Python must be installed.

For AI-assisted setup, download the [AI onboarding guide](docs/AI_ONBOARDING.md) and provide it together with the [installation prompt](docs/INSTALL_PROMPT.md). These documents identify the current baseline on the latest main branch and are intended to remain useful across releases.

Clone using the public HTTPS URL:

```bash
git clone https://github.com/myeongseok-kang/baai-maritime-dss.git
cd baai-maritime-dss
```

## Documentation

| Topic | Guide |
|---|---|
| Installation, execution, and results | [Extension README](extensions/hex_v03/README.md) |
| Mathematical model | [States, decisions, dynamics, and objective](extensions/hex_v03/docs/CURRENT_MATHEMATICAL_STRUCTURE_KO.md) |
| Algorithms and correctness | [Full/selective DP and default computational policy](extensions/hex_v03/docs/VERSION_SPEC.md) |
| Differences from the earlier version | [Baseline comparison](extensions/hex_v03/docs/BASELINE_DIFF.md) |
| Experiments and AI-assisted workflow | [User guide](extensions/hex_v03/docs/TEAM_HEX_GUIDE.md) |
| Version control | [Branch, PR, tag, and release workflow](docs/VERSIONING.md) · [Version history](docs/VERSIONS.md) |

## Quick start (Windows)

```powershell
cd extensions/hex_v03
py -3.12 -m venv .venv
.venv/Scripts/python.exe -m pip install -r requirements.txt
.venv/Scripts/python.exe scripts/check_version.py
.venv/Scripts/python.exe -m unittest discover -s tests -v
.venv/Scripts/python.exe -m unittest experimental_dp.test_kernel.SelectiveTests experimental_dp.test_threaded.ThreadedTests experimental_dp.test_policy.PolicyTests -v
.venv/Scripts/python.exe -m experimental_dp.experiment typhoon --steps 1 --output outputs/my_first
```

On macOS/Linux, use `python3.12` and `.venv/bin/python`. Open the resulting `dashboard.html` to inspect results. Initial setup and compilation may take time. A complete voyage is run only when `--complete` is explicitly specified.

The default computational policy uses full DP with up to eight internal threads when there is one unique weather field, and selective DP with up to nine scenario-level threads when there are multiple unique fields. The default settings are λ=0 and α=0.8, with a three-hour rolling horizon. No weather API or MILP solver is required, and no computational time limit is enforced.

## Reproducing the original rectangular-grid baseline

Use the [baseline documentation](docs/BASELINE.md) and the [original pinned version](https://github.com/myeongseok-kang/baai-maritime-dss/tree/v0.2.0-draft.1). Root-level `maritime_sim` and `configs/baseline.json` remain available. The root bootstrap is for the original rectangular-grid environment; use the separate environment above for the current extension.

Previously completed voyage results are records of the code used at the time. They are not presented as full-voyage reruns of the integrated version. This is an educational decision support system; it does not certify vessel safety or continuous-space global optimality.

## Contributions and usage

Local use does not require a GitHub account; an account is required to submit issues, forks, or pull requests on GitHub. See the [contribution guide](CONTRIBUTING.md). Public access does not grant direct write access to the original main branch.

The open-source license for the project's own source code is still under selection. Public visibility is distinct from permission to reuse or redistribute the source; do not assume unrestricted reuse before a LICENSE is finalized. See also [third-party notices](THIRD_PARTY_NOTICES.md). Historical tags retain their original release state.
