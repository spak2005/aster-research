<div align="center">

<a href="https://aster-research.vercel.app/"><img src="docs/media/landing-hero.jpg" alt="Aster Research: A question in. Evidence out." width="100%"/></a>

**A closed-loop research harness. An AI agent investigates a real scientific question with a real simulator, and every hypothesis, prediction, experiment, check and verdict is recorded so you can replay the reasoning.**

[**Open the observatory**](https://aster-research.vercel.app/) &nbsp;·&nbsp; [**Replay the fusion investigation**](https://aster-research.vercel.app/#/research/torax-iterhybrid-fixed-energy-v2) &nbsp;·&nbsp; [**Run your own**](#run-it-yourself)

![TORAX](https://img.shields.io/badge/simulator-TORAX_1.4.3-5ad6e8?labelColor=0b0e14) ![Python](https://img.shields.io/badge/Python-3.12-5ad6e8?labelColor=0b0e14&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-local_API-5ad6e8?labelColor=0b0e14&logo=fastapi&logoColor=white) ![React](https://img.shields.io/badge/React_19-Three.js-5ad6e8?labelColor=0b0e14&logo=react&logoColor=white) ![Replay](https://img.shields.io/badge/replay-no_keys_needed-f2a950?labelColor=0b0e14) ![License](https://img.shields.io/badge/license-MIT-5ad6e8?labelColor=0b0e14)

</div>

---

## Why this exists

AI can now propose experiments faster than anyone can read them. The scarce thing is no longer ideas, it is **trust**: knowing that a claim was earned, not narrated.

Science already has an answer to that problem, and it is not intelligence. It is procedure. You write the prediction down before you look. You fix the question and the measure of success before the data can tempt you. You try to break your own result. You keep the failures. You let something other than your own enthusiasm decide what you are allowed to claim.

Aster turns those norms into constraints the agent cannot negotiate with:

- The question, parameter bounds, objective and budget are **frozen** before the run starts.
- Every hypothesis carries a **prediction written before** the simulator runs.
- The agent **never touches the simulator**. A separate executor runs it and stores the raw output with a SHA-256 hash.
- Promising results are **challenged** on a finer grid and under perturbation, with tolerances set in advance.
- A **gate the agent cannot edit** decides which conclusion the evidence permits. "No supported improvement within budget" is a legitimate ending.

The result is not an answer. It is an **investigation you can audit**: a recording you can scrub through, where each frame shows only the evidence that existed at that moment.

The first recorded investigation shows the idea working. The agent found a heating profile that raised simulated fusion energy by about **2.3%**. Aster declined to call it a discovery: it sits below the **5%** threshold declared before the run, and the finer-grid baseline moved by **1.2%** on its own, close to the size of the effect. That refusal to overclaim is the product working, not failing.

<br/>

## What a run looks like

<img src="docs/media/replay-workspace.jpg" alt="The Aster workspace replaying the fusion investigation: research tree on the left, 3D plasma reconstruction in the centre, evidence panel on the right, transport controls below" width="100%"/>

<sub>The observatory replaying the recorded investigation. **Left:** the research tree grows as the agent branches and abandons ideas. **Centre:** a 3D reconstruction of the recorded plasma temperature profiles. **Right:** the evidence available at this exact event: the hypothesis, the prediction made before running, the measured result and the configuration. **Bottom:** scrub all 40 events at any speed.</sub>

<br/>

## The closed loop

<img src="docs/media/loop.svg" alt="The five-step loop: Question, Hypothesis, Experiment, Challenge, Conclusion, with a revise arc from Challenge back to Hypothesis and an append-only event log underneath" width="100%"/>

What makes this a harness rather than a script is the arc from step four back to step two, and that the record of *why* survives either way. Each actor has a narrow job:

| Actor | Can | Cannot |
|---|---|---|
| **Proposer** (LLM via Cursor CLI) | Pick heating location and width, state a hypothesis and a numeric prediction, choose to experiment, verify, revise or stop | Change power, duration, objective or budget. Run the simulator. Judge its own result. |
| **Harness** (`services/research/`) | Validate every request against the schema and remaining budget, append every event | Invent or edit results |
| **Executor** (`executor.py`) | Run TORAX, persist raw NetCDF, hash it | Choose what to run |
| **Gate** (`gate.py`) | Decide the verdict from thresholds fixed before the run | Be changed by the agent |

The proposer stores short decision summaries, not private chain of thought.

<br/>

## The first question: where should we heat a fusion plasma?

<img src="docs/media/plasma-core.jpg" alt="Close-up of the 3D tokamak reconstruction, coloured by recorded ion and electron temperature, with the configured heating location marked" width="100%"/>

<sub>Schematic axisymmetric reconstruction of TORAX's 1D radial temperature profiles, coloured 0–29 keV. The amber band marks the configured heating deposition. The browser runs no physics: every colour comes from a recorded solver frame.</sub>

> *At fixed total heating energy, can the system find a heating profile that improves integrated simulated fusion energy, and does that improvement survive stricter checks?*

The scenario is adapted from Google DeepMind's [TORAX](https://github.com/google-deepmind/torax) ITER-hybrid example, a 1D core-transport simulation of a tokamak:

| | |
|---|---|
| **Machine** | ITER-hybrid geometry (CHEASE), $R = 6.2$ m, $a = 2.0$ m, elongation 1.7, D–T 50/50 |
| **Heating** | Gaussian source, 51 MW for 1.0 s, so every run gets the same **51 MJ** |
| **Agent controls** | Deposition location $\rho_0 \in [0.05,\ 0.80]$ and width $\Delta\rho \in [0.05,\ 0.35]$, nothing else |
| **Objective** | Integrated fusion energy $E_{\text{fusion}} = \int_0^{1\text{ s}} P_{\text{fusion}} \mathrm{d}t$, in MJ |
| **Success bar** | **≥ 5%** over the matched-grid baseline, declared before the run |
| **Budget** | 9 solver calls, 3 of them reserved for verification |

### What happened

| Step | Heating ($\rho_0$, $\Delta\rho$) | $E_{\text{fusion}}$ | vs baseline |
|---|---|---|---|
| Baseline | 0.127, 0.073 | 110.36 MJ | |
| Hypothesis 1: deposit more on-axis | 0.05, 0.073 | 112.14 MJ | +1.6% |
| Hypothesis 2: on-axis **and** narrower | **0.05, 0.05** | **112.92 MJ** | **+2.3%** |
| Hypothesis 3: slightly off-axis | 0.09, 0.05 | 112.20 MJ | +1.7% |
| Hypothesis 4: split the difference | 0.07, 0.05 | 112.60 MJ | +2.0% |
| *Verify:* baseline on a finer grid | 0.127, 0.073 | 109.03 MJ | −1.2% |
| *Verify:* finalist on a finer grid | 0.05, 0.05 | 111.62 MJ | **+2.37% vs refined baseline** |
| *Verify:* finalist nudged by +0.03 in $\rho$ | 0.08, 0.05 | 112.41 MJ | −0.45% vs finalist |

The proposer stopped with one search slot unused. The gate's verdict: **Inconclusive**, *best matched-grid candidate gain 2.32% is below 5.0% threshold.* On-axis, narrower heating does help in this scenario, but by less than the predeclared bar and by an amount comparable to numerical sensitivity.

<img src="docs/media/objective-and-verdict.jpg" alt="Bar chart of integrated fusion energy for every experiment in run order, followed by the Inconclusive conclusion card traced to eight experiment ids" width="100%"/>

<sub>Every experiment, in run order, including the verification runs. The conclusion is withheld until the final event and links to the exact experiment ids it rests on.</sub>

<br/>

## Evidence you can check

<img src="docs/media/dossier-charts.jpg" alt="Metric cards and charts: radial temperature profile against the baseline with the heating band, and cumulative fusion energy over simulation time" width="100%"/>

- **Raw outputs, hashed.** Every experiment links its original TORAX NetCDF file and its SHA-256. [`scripts/check_public.py`](scripts/check_public.py) recomputes every hash in every published recording.
- **Typed contract.** Recordings validate against [`contracts/recording.schema.json`](contracts/recording.schema.json) with a dependency-free [validator](scripts/validate_recording.py).
- **No hindsight.** Playback is a reducer over the event log ([`apps/web/src/replay/`](apps/web/src/replay)). A summary shown at event *n* uses only evidence that existed at event *n*.
- **Pixels trace to data.** The release checks compare 213 rendered profile frames against the raw NetCDF and 125 event snapshots for future-evidence leakage ([release report](docs/RELEASE_REPORT.md)).
- **Failures are first-class.** Abandoned branches, failed ideas and inconclusive verdicts stay in the record. An earlier [six-experiment run](public/recordings/) kept a broad-heating idea that lost 7.8%.

<br/>

## Architecture

<img src="docs/media/architecture.svg" alt="Architecture: on the local machine, the proposer sends decisions to the harness, which runs the TORAX executor; metrics feed a challenge step and a gate the agent cannot edit, while prior evidence flows back to the proposer. The event log, raw NetCDF with hashes and the recording JSON are published to a static observatory that replays them with no model, keys or solver." width="100%"/>

Science backends plug in behind one narrow interface. The agent only ever sees what an adapter declares:

```python
class ScientificAdapter(Protocol):
    """All the harness may know about a backend."""

    def describe(self) -> Capabilities: ...
    def validate(self, config) -> Validation: ...
    def execute(self, config, budget) -> Handle: ...
    def extract_observations(self, outputs) -> Observations: ...
    def verification_cases(self, candidate, baseline) -> list[CheckSpec]: ...
    def cancel(self, handle) -> CancelOutcome: ...
```

`describe` declares the controls, ranges and units. `validate` gives a typed accept or reject. `execute` runs the backend and stores its outputs unmodified. `extract_observations` turns them into normalised metrics. `verification_cases` defines the checks a claim must survive. `cancel` reports an explicit outcome.

TORAX is the one working adapter today. See the [adapter guide](docs/ADAPTER_GUIDE.md) for what a second backend needs.

| Layer | Technology |
|---|---|
| Observatory | React 19, TypeScript, Vite 7, Three.js, React Three Fiber, Drei |
| Research API | Python 3.12, FastAPI, Uvicorn, Pydantic, bound to `127.0.0.1` only |
| Science | TORAX 1.4.3 on JAX, xarray, NetCDF |
| Proposer | Authenticated Cursor CLI; `cursor-grok-4.6-high-fast` in the recorded study |
| Hosting | Static frontend on Vercel. Research compute stays on your machine. |

<br/>

## Run it yourself

### Replay a recorded investigation (no keys, no Python)

Requires Node 22.12+.

```sh
git clone https://github.com/spak2005/aster-research.git
cd aster-research
npm ci
npm run dev
```

Open the printed URL and choose **Where should we heat a fusion plasma?** This plays the committed [v2 recording](public/recordings/torax-iterhybrid-fixed-energy-v2.json), the reproducible demo artifact.

### Run a fresh investigation

Requires Python 3.12, [uv](https://docs.astral.sh/uv/) and an authenticated [Cursor CLI](https://cursor.com/docs/cli/overview). No OpenAI, Anthropic or xAI key is needed.

```sh
uv venv --python 3.12
uv pip install --python .venv/bin/python -r requirements.lock.txt
agent login
npm ci
npm run dev:all
```

The API listens on `127.0.0.1:8765` and Vite proxies `/api`. In the site's **Start an investigation** flow, use the fixed-energy heating preset with a nine-experiment budget so verification has its reserved slots. Fresh runs are stochastic: expect different proposals from the recording. Measured on an Apple M3 Pro (18 GB); other platforms are not yet verified.

<details>
<summary><b>Optional environment variables</b></summary>

<br/>

The backend does **not** load `.env` on its own: `cp .env.example .env`, edit it, then `set -a; . ./.env; set +a` before `npm run dev:all`.

| Variable | Purpose / default |
| --- | --- |
| `RESEARCH_MODEL` | Cursor model id; `cursor-grok-4.6-high-fast` |
| `CURSOR_AGENT_BIN` | Cursor CLI executable; auto-detected `agent` |
| `JAX_PLATFORMS` | Simulator compute backend; `cpu` |
| `XLA_PYTHON_CLIENT_PREALLOCATE` | JAX memory preallocation; `false` |
| `HARNESS_RUNTIME_DIR` | Experiment output directory; `runtime/` |
| `RESEARCH_PROPOSER_CWD` | Proposer working directory; `runtime/proposer/` |

</details>

### Verify the evidence

```sh
npm run test:contracts
npm run check
.venv/bin/python -m unittest discover -s tests/research -v
python3 scripts/validate_recording.py public/recordings/torax-iterhybrid-fixed-energy-v2.json
python3 scripts/check_public.py
```

<br/>

## What this does not establish

- **One adapter, not general research automation.** Only the TORAX heating study is implemented.
- **A simplified scenario.** Constant transport, frozen current and density, no pedestal, a 1-second horizon. A gain here is evidence within this numerical scenario, not a reactor prediction or new physics.
- **Refinement is not validation.** A finer grid checks numerics, not reality.
- **No claim that the AI beats ordinary search.** The bundled [fixed-grid reference](public/recordings/) with the same budget is a sanity check, not a benchmark.
- **The 3D torus is a schematic** built from 1D profiles, not simulated turbulence. See [scientific provenance](docs/SCIENTIFIC_PROVENANCE.md).

**Next:** a second scientific adapter to test portability, learned transport and longer horizons with domain experts, repeated equal-budget comparisons across seeds, and hosted workers so researchers can launch runs without local setup.

<br/>

## Acknowledgements

Physics by [TORAX](https://github.com/google-deepmind/torax) (Google DeepMind, Apache-2.0); the scenario adapts its ITER-hybrid predictor-corrector example. Interface built on React, Three.js, React Three Fiber and Vite. Design notes: [canonical plan](CANONICAL_PLAN.md) · [build contract](docs/BUILD_CONTRACT.md).

## License

[MIT](LICENSE). TORAX is a separate project under Apache-2.0; its license covers the simulator, not this repository.
