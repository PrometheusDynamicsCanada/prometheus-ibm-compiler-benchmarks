# Same-Window 3-Compiler Tournaments on IBM Heron (`3Q` to `13Q`)

*Portfolio Hub: [Prometheus Quantum Overview](https://github.com/PrometheusDynamicsCanada/prometheus-quantum-overview) · [Detailed Technical Report](DETAILED_TECHNICAL_REPORT.md) · [Public Disclosure](PUBLIC_DISCLOSURE.md)*

**Running Qiskit SABRE O3, Quantinuum TKET, and Prometheus inside the same batch job window across 3 IBM processors eliminated hourly drift and showed why candidate selection across compilers wins.**

## At a Glance

- **`99` same-window 3-way tournaments (`297` circuits, `3Q-13Q`):** Prometheus beat SABRE O3 in **`65/99` (`65.7%`)** and TKET in **`89/99` (`89.9%`)** runs (`84/99` shallower or equal depth vs. SABRE).
- **Pre-committed validation suite (`144` executions):** Won **`16/18` (`88.9%`)** vs. SABRE and **`15/18` (`83.3%`)** vs. TKET (`6/6` at `12` qubits).
- **Why multi-compiler selection matters:** SABRE still won `32/99` and TKET `5/99` shallow cascades (`GHZ`, `W-State`, bounded-`ZZ`), showing why Prometheus evaluates candidates alongside baselines rather than forcing one pass blindly.
- **Hardware scope:** `10` batch IBM Heron jobs (`dbc9olfi0auc73dug6ig`..`dbgjtecdgr2s73crlre0`), `441` physical circuits, and `755,712` physical shots across `ibm_fez`, `ibm_marrakesh`, and `ibm_kingston`.

![Odd vs. Even Qubit Width Sweep Across Three IBM Processors](assets/fig1_odd_even_scale_sweep.png)
*Same-window output-distribution overlap across odd and even widths (`3Q-13Q`) on `ibm_fez`, `ibm_marrakesh`, and `ibm_kingston` (`54` tournaments).*

---

## Executive Summary (`10` IBM Batch Jobs, `441` Circuits, `755,712` Shots)

| Benchmark Suite | Jobs (`Circuits / Shots`) | Wins vs. SABRE `(↑)` | Wins vs. TKET `(↑)` | Mean $F_B$ (`S / T / Prom`) `(↑)` | Mean `2Q` `CZ` (`S / T / Prom`) `(↓)` | Mean Depth (`S / T / Prom`) `(↓)` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Exp 1: Odd/Even Sweep (`3Q-13Q`)** | `3` (`162` / `331,776`) | **`38 / 54` (`70.4%`)** | **`49 / 54` (`90.7%`)** | `0.8588` / `0.7559` / **`0.8652`** | `43.67` / `73.11` / **`38.69`** | `87.59` / `132.11` / **`74.98`** |
| **Exp 2: `15`-Algorithm Matrix (`9Q`)** | `3` (`135` / `276,480`) | **`27 / 45` (`60.0%`)** | **`40 / 45` (`88.9%`)** | `0.8278` / `0.6969` / **`0.8304`** | `45.00` / `60.87` / **`44.29`** | **`105.98`** / `148.33` / `107.09` |
| **Combined `99` Tournaments** | **`6` (`297` / `608,256`)** | **`65 / 99` (`65.7%`)** | **`89 / 99` (`89.9%`)** | `0.8447` / `0.7291` / **`0.8494`** | `44.27` / `67.55` / **`41.23`** | `95.95` / `139.48` / **`89.58`** |
| **Exp 3: Pre-Committed Suite (`6Q-12Q`)** | **`4` (`144` / `147,456`)** | **`16 / 18` (`88.9%`)** | **`15 / 18` (`83.3%`)** | **`6/6` wins at `12Q`** (`F_H` metric) | **`14 / 18`** shallower/equal vs. S | **`6/6` dispatch wins** vs. Fixed A/B |

*Metric Key:* Exps 1-2 report $F_B = \sum_x \sqrt{P_{\text{ideal}}(x)P_{\text{meas}}(x)}$ ([`heron_156q_99tournaments_297circuits.csv`](data/heron_156q_99tournaments_297circuits.csv)); Exp 3 reports $F_H = F_B^2$ ([`validation_suite_144_executions/`](validation_suite_144_executions/)).

- **Offline verifiers:** `python scripts/verify_ledger.py` & `python validation_suite_144_executions/check_scoring.py`
- **Start a supported pilot:** [william@prometheusdynamics.ca](mailto:william@prometheusdynamics.ca) | [prometheusdynamics.ca](https://prometheusdynamics.ca)

---

## Odd/Even Sub-Splits, 15-Algorithm Matrix Figure & Per-Family Breakdown

<details>
<summary><strong>Expand Odd vs. Even Splits, Pre-Committed Multi-QPU Sub-Cohorts & 15-Algorithm Chart - Click to expand</strong></summary>

- **Odd widths (`3,5,7,9,11,13Q`, `30` tournaments):** **`22/30` (`73.3%`)** vs. SABRE, **`27/30` (`90.0%`)** vs. TKET; mean $F_B$ `0.8494 / 0.7307 /` **`0.8568`**; `CZ` `45.27 / 77.73 /` **`40.20`**.
- **Even widths (`4,6,8,10,12Q`, `24` tournaments):** **`16/24` (`66.7%`)** vs. SABRE, **`22/24` (`91.7%`)** vs. TKET; mean $F_B$ `0.8705 / 0.7873 /` **`0.8756`**; `CZ` `41.67 / 67.33 /` **`36.79`**.
- **Where baselines led (`Exp 2` `9Q`):** Prometheus led QFT, Grover, `SU2` VQE, Quantum Volume, and Bipartite graphs; SABRE led shallow bounded-`ZZ` QAOA (`0.8634` vs. `0.8259`), `GHZ` (`0.7256` vs. `0.7114`), and `W-State` (`0.6096` vs. `0.6052`). Full `TVD` and `HOP` columns are in [`data/heron_156q_99tournaments_297circuits.csv`](data/heron_156q_99tournaments_297circuits.csv) and [`DETAILED_TECHNICAL_REPORT.md`](DETAILED_TECHNICAL_REPORT.md).

![15 Algorithm Matrix](assets/fig2_15_algorithm_matrix.png)

</details>
