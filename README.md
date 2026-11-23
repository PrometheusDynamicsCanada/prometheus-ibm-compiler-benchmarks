# Same-Window 3-Compiler Tournaments on IBM Heron (`3Q` to `13Q`)

*Portfolio Hub: [Prometheus Quantum Overview](https://github.com/PrometheusDynamicsCanada/prometheus-quantum-overview) · [Detailed Technical Report](DETAILED_TECHNICAL_REPORT.md) · [Public Disclosure](PUBLIC_DISCLOSURE.md)*

## Introduction

- **The question:** When Qiskit SABRE O3, Quantinuum TKET, and Prometheus run inside the exact same batch window (removing hourly calibration drift), which circuit types favor Prometheus and which favor stock baselines?
- **The test:** Across `10` batch IBM Heron jobs (`dbc9olfi0auc73dug6ig`..`dbgjtecdgr2s73crlre0`, `441` physical circuits, `755,712` shots on `ibm_fez`, `ibm_marrakesh`, and `ibm_kingston`), we executed `99` three-way same-window tournaments across odd and even widths (`3Q-13Q`) and `15` algorithm families (`9Q`), plus a pre-committed `144`-execution validation suite (`6Q-12Q`).
- **The finding:** Prometheus beat SABRE O3 in **`65/99` (`65.7%`)** and TKET in **`89/99` (`89.9%`)** tournaments, and won **`16/18` (`88.9%`)** configurations in the pre-committed suite (`6/6` at `12` qubits).
- **The significance:** Explains why Prometheus evaluates candidates alongside SABRE and TKET rather than replacing them: non-local algorithms gain from Prometheus, while trivial shallow cascades stay at parity or favor baselines.
- **The boundary:** SABRE O3 won `32/99` and TKET `5/99` individual runs, led by shallow `GHZ` (`0.7256` vs. `0.7114`), `W-State` (`0.6096` vs. `0.6052`), and bounded-`ZZ` QAOA (`0.8634` vs. `0.8259`).
- **The evidence:** Opening width-sweep chart and summary table below, with algorithm-family breakdowns and offline verifiers underneath.

![Odd vs. Even Qubit Width Sweep Across Three IBM Processors](assets/fig1_odd_even_scale_sweep.png)
*Opening summary: Same-window output-distribution agreement across odd and even widths (`3Q-13Q`) on `ibm_fez`, `ibm_marrakesh`, and `ibm_kingston` (`54` tournaments).*

---

## Executive Summary (`10` IBM Batch Jobs, `441` Circuits, `755,712` Shots)

| Benchmark Suite | Jobs (`Circuits / Shots`) | Wins vs. SABRE `(↑)` | Wins vs. TKET `(↑)` | Mean Agreement $F_B$ (`S / T / Prom`) `(↑)` | Mean `2Q` `CZ` (`S / T / Prom`) `(↓)` | Mean Depth (`S / T / Prom`) `(↓)` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Exp 1: Odd/Even Sweep (`3Q-13Q`)** | `3` (`162` / `331,776`) | **`38 / 54` (`70.4%`)** | **`49 / 54` (`90.7%`)** | `0.8588` / `0.7559` / **`0.8652`** | `43.67` / `73.11` / **`38.69`** | `87.59` / `132.11` / **`74.98`** |
| **Exp 2: `15`-Algorithm Matrix (`9Q`)** | `3` (`135` / `276,480`) | **`27 / 45` (`60.0%`)** | **`40 / 45` (`88.9%`)** | `0.8278` / `0.6969` / **`0.8304`** | `45.00` / `60.87` / **`44.29`** | **`105.98`** / `148.33` / `107.09` |
| **Combined `99` Tournaments** | **`6` (`297` / `608,256`)** | **`65 / 99` (`65.7%`)** | **`89 / 99` (`89.9%`)** | `0.8447` / `0.7291` / **`0.8494`** | `44.27` / `67.55` / **`41.23`** | `95.95` / `139.48` / **`89.58`** |
| **Exp 3: Pre-Committed Suite (`6Q-12Q`)** | **`4` (`144` / `147,456`)** | **`16 / 18` (`88.9%`)** | **`15 / 18` (`83.3%`)** | **`6/6` wins at `12Q`** ($F_H$ metric) | **`14 / 18`** shallower/equal vs. S | **`6/6` dispatch wins** vs. Fixed A/B |

*Metric Key:* Exps 1-2 report output-distribution agreement $F_B = \sum_x \sqrt{P_{\text{ideal}}(x)P_{\text{meas}}(x)}$; Exp 3 reports $F_H = F_B^2$.

---

## Inspect the Evidence & Reproduce Supported Checks Offline

- **Commands:** `python scripts/verify_ledger.py` & `python validation_suite_144_executions/check_scoring.py`
- **Dependencies & measured runtime:** Python 3 standard library / `numpy` (`0` cloud credentials, **`~0.04 s`** measured runtime).
- **Start a pilot:** [william@prometheusdynamics.ca](mailto:william@prometheusdynamics.ca) | [prometheusdynamics.ca](https://prometheusdynamics.ca)

---

## Odd/Even Sub-Splits & 15-Algorithm Matrix Figure

<details>
<summary><strong>Expand Odd vs. Even Splits & 15-Algorithm Chart - Click to expand</strong></summary>

- **Odd widths (`3,5,7,9,11,13Q`, `30` tournaments):** **`22/30` (`73.3%`)** vs. SABRE, **`27/30` (`90.0%`)** vs. TKET; mean $F_B$ `0.8494 / 0.7307 /` **`0.8568`**.
- **Even widths (`4,6,8,10,12Q`, `24` tournaments):** **`16/24` (`66.7%`)** vs. SABRE, **`22/24` (`91.7%`)** vs. TKET; mean $F_B$ `0.8705 / 0.7873 /` **`0.8756`**.

![15 Algorithm Matrix](assets/fig2_15_algorithm_matrix.png)

</details>
