# Team formulation (source of truth for the code)

Text version of `docs/team/formulation.pdf` (updated base model, v3) and `docs/team/parameters.pdf` (v4).
The code in `model/` does exactly what this file says. If the team changes the formulation, change this file first.

The model is a **MILP**: $z^{PV}_v, z^{B}_v \in \lbrace 0,1 \rbrace$; everything else is continuous.

## Sets
| Symbol | Meaning |
|---|---|
| $V = \lbrace 2028, 2040 \rbrace$ | investment years |
| $Y = \lbrace 2028, 2031, 2037, 2043, 2049 \rbrace$ | representative operating years |
| $T = \lbrace 1, \dots, 8760 \rbrace$ | hours ($t = 1$ is Jan 1, 1 AM) |
| $A = \lbrace 2028, \dots, 2052 \rbrace$, $A_y$ | calendar years, and the calendar years represented by $y$ |
| $D = \lbrace 1, \dots, 365 \rbrace$, $T_d = \lbrace 24(d-1)+1, \dots, 24d \rbrace$ | days, and the 24 hours of day $d$ |
| $J$ | existing campus PV arrays |

| $y$ | $A_y$ | $W_y$ | Builds operating |
|---|---|---|---|
| 2028 | 2028 | 1.000 | existing PV only (2028 build is paid for, not yet running) |
| 2031 | 2029–2034 | 5.076 | existing + 2028 build |
| 2037 | 2035–2040 | 3.788 | existing + 2028 build (2040 build paid for, not yet running) |
| 2043 | 2041–2046 | 2.826 | existing + 2028 and 2040 builds (2028 battery replaced in 2043) |
| 2049 | 2047–2052 | 2.109 | existing + 2028 and 2040 builds |

## Decision variables
- $x^{PV}_v, x^{B}_v \ge 0$: PV (kW) and battery (kWh) built in year $v$; $z^{PV}_v, z^{B}_v \in \lbrace 0,1 \rbrace$: build or not
- $CapB_y \ge 0$: battery capacity operating in year $y$
- $pv_{y,t}, g^{imp}_{y,t}, g^{exp}_{y,t}, ch_{y,t}, dis_{y,t} \ge 0$; $soc_{y,t} \ge 0$ ($t = 0, \dots, 8760$)
- $f_{y,t}$ free: demand shift

## Objective
$$
\min Z = C^{inv} + C^{OM} + C^{rep} - C^{RV} + C^{grid}
$$

$$
C^{inv} = \sum_{v \in V} D_v \left( c^{PV}_v x^{PV}_v + F^{PV} z^{PV}_v + c^{B}_v x^{B}_v + F^{B} z^{B}_v \right)
$$

$$
C^{OM} = \sum_{y \in Y} W_y \left( m^{PV} \sum_{v < y} x^{PV}_v + \sum_{v < y} m^{B}_{y,v} x^{B}_v \right)
$$

$$
C^{rep} = D_{2043}\, c^{rep}_{2043}\, x^{B}_{2028}
$$

$$
C^{RV} = D_{2053} \left( \tfrac{1}{25} c^{PV}_{2028} x^{PV}_{2028} + \tfrac{13}{25} c^{PV}_{2040} x^{PV}_{2040} + \tfrac{3}{15} c^{B}_{2040} x^{B}_{2040} + \tfrac{6}{15} c^{rep}_{2043} x^{B}_{2028} \right)
$$

$$
C^{grid} = \sum_{y \in Y} W_y \sum_{t \in T} \left( c^{imp}_t g^{imp}_{y,t} - c^{exp}_t g^{exp}_{y,t} \right), \qquad c^{exp}_t = \min\left( c^{exp}, c^{imp}_t \right)
$$

The export credit cap $c^{exp}_t = \min(c^{exp}, c^{imp}_t)$ is a team decision: the export credit is never higher than
that hour's import price, so buying power and selling it back earns nothing. This only matters when an import price is
below 6.41¢/kWh, which happens in the import price × 0.5 sensitivity.

## Carbon emissions (code: `emissions()` in `model/microgrid.py`)
$$
E^{CO_2} = \sum_{y \in Y} n_y \sum_{t \in T} e^{grid} g^{imp}_{y,t}, \qquad n_y = \lvert A_y \rvert = (1, 6, 6, 6, 6)
$$
- Calculated after solving, from the imports the model chose. It is not in the objective or the constraints.
- Not discounted, because a kg of CO₂ has the same impact in any year. Exports get no credit for avoided emissions.
- Reported for every run (base, resilience, alternative objectives).

## Constraints (numbering used in the code)
$$
PV^{min} z^{PV}_v \le x^{PV}_v \le PV^{max} z^{PV}_v \quad \forall v \tag{1}
$$

$$
B^{min} z^{B}_v \le x^{B}_v \le B^{max} z^{B}_v \quad \forall v \tag{2}
$$

$$
\sum_{v \in V} x^{PV}_v \le PV^{max} \tag{3}
$$

$$
\sum_{v \in V} x^{B}_v \le B^{max} \tag{4}
$$

$$
CapB_y = \sum_{v < y} x^{B}_v \quad \forall y \tag{5}
$$

$$
pv_{y,t} \le CF_{y,t} \left( E_y + \sum_{v < y} d_{y,v}\, x^{PV}_v \right) \Delta t \quad \forall y, t \tag{6}
$$

$$
soc_{y,t} = soc_{y,t-1} + \eta\, ch_{y,t} - \frac{dis_{y,t}}{\eta} \quad \forall y, t \tag{7}
$$

$$
SOC^{min} CapB_y \le soc_{y,t} \le CapB_y \quad \forall y, t \tag{8}
$$

$$
ch_{y,t},\ dis_{y,t} \le \frac{CapB_y}{h^{B}} \Delta t \quad \forall y, t \tag{9}
$$

$$
soc_{y,0} = soc_{y,8760} = SOC^{0} CapB_y \quad \forall y \tag{10}
$$

$$
g^{imp}_{y,t} + pv_{y,t} + dis_{y,t} = L_{y,t} + f_{y,t} + ch_{y,t} + g^{exp}_{y,t} \quad \forall y, t \tag{11}
$$

$$
g^{imp}_{y,t} \le G^{imp,max} \Delta t \quad \forall y, t \tag{12}
$$

$$
g^{exp}_{y,t} \le G^{exp,max} \Delta t \quad \forall y, t \tag{13}
$$

$$
-F^{-}_{y,t} \le f_{y,t} \le F^{+}_{y,t} \quad \forall y, t \tag{14}
$$

$$
\sum_{t \in T_d} f_{y,t} = 0 \quad \forall y, d \tag{15}
$$

## Derived parameters
- Discount factors: $D_a = (1+r)^{-(a-2028)}$, $W_y = \sum_{a \in A_y} D_a$
- Existing PV: $E_y = \sum_{j \in J} E^{PV}_j (1-\delta)^{y-a_j}$ if $y < a_j + l^{PV}$, else 0
- PV degradation: $d_{y,v} = (1-\delta)^{y-v-1}$ for $y > v$
- Demand: $L_{y,t} = L_{0,t} (1+g)^{y-2026}$
- Critical load $C_{y,t}$ = the lowest $L_{y,t}$ in the day of hour $t$; yearly peak $P^{max}_y = \max_t L_{y,t}$
- Flexibility bounds: $F^{-}_{y,t} = \min \lbrace \varphi L_{y,t},\ L_{y,t} - C_{y,t} \rbrace$, $F^{+}_{y,t} = \min \lbrace \varphi L_{y,t},\ P^{max}_y - L_{y,t} \rbrace$

## Resilience analysis (`docs/team/resilience.pdf`, code: `model/extensions.py`)
A version of the base model. All base constraints apply unless changed below. PV and battery sizes are re-optimized in each run.
- $\alpha_{y,t} \in [0,1]$: fraction of grid capacity available (1 normal, 0.5 partial restriction, 0 complete outage)
- $u_{y,t} \ge 0$: unmet demand (kWh); $M = 10$ CAD/kWh: penalty per kWh unmet (team decision; the report still needs a reason for this value)

$$
\min Z^{res} = C^{inv} + C^{OM} + C^{rep} - C^{RV} + C^{grid} + C^{unmet}, \qquad C^{unmet} = M \sum_{y \in Y} W_y \sum_{t \in T} u_{y,t}
$$

$$
pv_{y,t} + g^{imp}_{y,t} + dis_{y,t} + u_{y,t} = L_{y,t} + f_{y,t} + ch_{y,t} + g^{exp}_{y,t} \tag{11'}
$$

$$
g^{imp}_{y,t} \le \alpha_{y,t} G^{imp,max} \tag{12'}
$$

$$
g^{exp}_{y,t} \le \alpha_{y,t} G^{exp,max} \tag{13'}
$$

$$
0 \le u_{y,t} \le (1 - \alpha_{y,t}) L_{y,t} \quad \text{(unmet demand only during disruptions)}
$$

- Runs: (1) normal, $\alpha = 1$ everywhere (= base model); (2) partial, $\alpha = 0.5$ for the 24 h of the peak-demand day;
  (3) complete outage, $\alpha = 0$ for the same 24 h. Peak-demand day = July 2 ($k = 183$). It has both the highest hour and the highest
  daily energy, and it is the same day in every representative year because every hour grows at the same rate.
- Report for each run: PV and battery capacity, lifecycle cost, total unmet demand, emissions.
- Limitations: the outage happens once in every calendar year that a representative year stands for, and the model
  knows it is coming (the battery can charge beforehand).
- Code: the base model already has $u$, with upper bound 0, so base (11) is unchanged. `add_outage` sets the $\alpha$ bounds,
  the $u$ bound and the $M$ cost on $u$.

## Alternative objectives and non-zero battery test (code: `model/extensions.py`)
Each is a separate run on the base model. $Z$ is the base lifecycle cost, and $Z^*$ is its lowest value from the base run.

**Alt. objective 1, minimize grid imports** (not discounted, because imports are physical amounts), subject to all base
constraints and the cost cap, $\varepsilon = 0.10$:

$$
\min Z^{imp} = \sum_{y \in Y} n_y \sum_{t \in T} g^{imp}_{y,t} \qquad \text{s.t.} \quad Z \le (1 + \varepsilon) Z^*
$$

**Alt. objective 2, minimize peak grid draw**, with a new variable $P^{peak} \ge 0$ (kW), all base constraints and the cost cap:

$$
\min Z^{peak} = P^{peak} \qquad \text{s.t.} \quad g^{imp}_{y,t} \le P^{peak} \ \ \forall y, t, \quad Z \le (1 + \varepsilon) Z^*
$$

- **Tie-break (both alternative objectives):** solved in two steps. First the alternative objective, then the lowest $Z$
  among the solutions that are equally good for it (Gurobi multi-objective with priorities). Without this step, the
  reported cost and emissions could come from any of the equally good solutions. (Added by P4; the team can remove it.)

**Non-zero battery test:** lifecycle cost objective plus

$$
\sum_{v \in V} x^{B}_v \ge B^{Test}, \qquad B^{Test} = B^{min} = 4{,}000 \text{ kWh}
$$

Together with (2), this means $z^{B}_v = 1$ in at least one investment year.

## Baseline and comparison of approaches (code: `model/extensions.py`, `analysis/run_cases.ipynb`)
(Chosen by P4 from the options proposed; the team can change them.)
- **Baseline:** no new investment, $x^{PV}_v = x^{B}_v = z^{PV}_v = z^{B}_v = 0$. All other constraints and the cost objective stay.
  Official baseline: $\varphi = 0$ (UW today, no load shifting). A second version with $\varphi = 0.10$ shows how much of the saving
  comes from load shifting and how much from PV/battery investment.

$$
\text{Equivalent annual saving} = \frac{\text{lifecycle saving}}{\sum_{a=2028}^{2052} D_a}
$$

- **Comparison of approaches:** MILP (base) vs LP relaxation ($z^{PV}_v, z^{B}_v \in [0, 1]$) vs MILP without demand
  flexibility ($\varphi = 0$), compared on lifecycle cost, design, model size and solve time.

## Sensitivity analysis and stress cases (team spec, code: `analysis/run_cases.ipynb`)
Stress cases are labelled A–F so they aren't confused with the solar scenarios S1–S3.
Lifecycle cost objective and all base constraints. Every run starts from the base parameters.
- Sensitivity 1, battery capital cost: $c^{B}_{2028}$, $c^{B}_{2040}$ and $c^{rep}_{2043}$ × {0.50, 0.75, 1.00, 1.25, 1.50} ($F^{B}$ and $m^{B}$ unchanged;
  $C^{RV}$ uses the scaled costs). If no battery is built, find the break-even multiplier by bisection (repeatedly halving the interval).
- Sensitivity 2, grid import price: all TOU prices × {0.50, 0.75, 1.00, 1.25, 1.50}; $c^{exp}$ unchanged. When
  $c^{imp}_t < c^{exp}$ (× 0.5, off-peak hours), the export credit is capped at $c^{imp}_t$, so reselling earns nothing.
- Sensitivity 3, PV capital cost: $c^{PV}_{2028}$ and $c^{PV}_{2040}$ × {0.50, 0.75, 1.00, 1.25, 1.50} ($F^{PV}$ and $m^{PV}$ unchanged;
  $C^{RV}$ uses the scaled costs).
- A low solar: lowest-generation scenario (S1, 1,544 kWh/kW per year) in every representative year.
- B high growth: $g = 0.04$. C discount rate: $r = 0.03$ and $0.07$. D no export credit: $c^{exp} = 0$.
- E: low solar + battery cost × 1.5 + import price × 0.75. F: low solar + $g = 0.04$ + import price × 1.5.
- Runs with no feasible solution are solved again with $u_{y,t} \le L_{y,t}$ in every hour and $C^{unmet} = M \sum_y W_y \sum_t u_{y,t}$,
  using the same $M = 10$ CAD/kWh as the resilience analysis (team decision: one penalty everywhere).
- Physical totals use $n_y$ (not discounted); money totals use $W_y$.

## Parameter values
| Symbol | Value | Source |
|---|---|---|
| $r$ | 0.05 | ISED cost-benefit analysis |
| $c^{PV}_v$ | 1,998 (2028), 1,322 (2040) CAD/kW | NLR ATB 2025, commercial PV |
| $F^{PV}$ | 25,300 CAD | NLR 83586 (USD 18,053 × 1.4) |
| $m^{PV}$ | 24.68 CAD/kW/yr | NLR ATB 2025 |
| $PV^{max}$ / $PV^{min}$ | 6,860 / 200 kW | Campus Plan / ATB reference system |
| $J$: $E^{PV}_j$, $a_j$ | 60 kW (2012), 10 kW (2024) | EV3 arrays (progress report, Table 5) |
| $l^{PV}$, $\delta$ | 25 yr, 0.005 | ATB / UW Climate Institute |
| $CF_{y,t}$ | EV3 scenario by year: 2028 S1, 2031 S2, 2037 S3, 2043 S1, 2049 S2 (`S1_frac`… in `data/processed/Solar PV data cleaned.csv`) | given data (P2); team decision |
| $c^{B}_v$ | 410.2 (2028), 309.4 (2040) CAD/kWh (USD 293 / 221 × 1.4) | NLR battery cost projections, 2025 update |
| $c^{rep}_{2043}$ | 292.6 CAD/kWh (USD 209 × 1.4) | NLR battery cost projections, 2025 update |
| $F^{B}$ | 50,000 CAD | DOE PV system cost benchmarks |
| $m^{B}_{y,v}$ | 2028 battery 17.81, 2040 battery 14.23, replacement 13.34 CAD/kWh/yr (2028 battery uses 13.34 from $y = 2043$, team decision) | IESO APO 2024 Resource Costs |
| $B^{max}$ / $B^{min}$ | 17,000 / 4,000 kWh | Elora-Fergus BESS land use / NLR ATB 2025 |
| $\eta$, $h^{B}$ | 0.92195 (= √0.85), 4 h | NLR ATB 2025 battery |
| $SOC^{min}$, $SOC^{0}$ | 0.10, 0.50 | |
| $g$ | 0.02 | IESO 2026 APO (about 2.1%/yr reference) |
| $\varphi$ | 0.10 | |
| $c^{imp}_t$ | 0.091 / 0.146 / 0.189 CAD/kWh (off / mid / on-peak) | OEB TOU, Nov 2026 |
| $c^{exp}$ | 0.0641 CAD/kWh (constant) | IESO 2025 Year in Review |
| $G^{imp,max}$ / $G^{exp,max}$ | 30,436 / 6,860 kW | P5 |
| $\Delta t$ | 1 h | |
| $e^{grid}$ | 0.059 kg CO₂e/kWh (constant) | team formulation (source to be cited in the report) |
| $\varepsilon$ | 0.10 (alternative objectives: $Z \le 1.1 Z^*$) | team decision (Q12) |
| $B^{Test}$ | 4,000 kWh (= $B^{min}$) | team decision (Q12) |

## Open questions
Any value not yet confirmed is set to `None` in `model/params.py`, and the model won't run until it is set.

**Answered by parameters v4:** battery costs (Q1), battery O&M (Q2; 2028 battery uses 13.34 from $y = 2043$), export price and cap still
6.41¢ / 6,860 kW (Q5), $B^{min}$ = 4,000 confirmed (Q6), flexibility symbol is $\varphi$ (Q9; Table 4 of the report still says $\beta$).

**Answered by the team:** Q3, $E_y$ uses the report formula (60 kW EV3 array retires in 2037): 65.2, 64.2, 9.4, 9.1, 0 kW.
  The 62.3 / 60.5 / 58.7 kW values on the parameter sheet are out of date.
  Q4, solar uses alternating scenarios $CF_{y,t}$ (not the average): 2028 S1, 2031 S2, 2037 S3, 2043 S1, 2049 S2.
  The report's constraint (6) and Table 4 should change $CF_t$ to $CF_{y,t}$.
  Q7, $G^{imp,max}$ = 30,436 kW and the TOU prices are the same in every representative year. The import limit is the
  projected 2052 peak demand + 10%, and prices stay constant in real terms (demand still grows 2%/yr).
  Q8, the TOU schedule uses the data calendar (Oct 2025 to Sep 2026) in every representative year, so peak hours line
  up with the weekdays and holidays in the demand data (assumption: the same calendar repeats every year).

**Answered by the updated base model (Final Project 6):** Q10, carbon is reported only, $E^{CO_2} = \sum_y n_y \sum_t e^{grid} g^{imp}_{y,t}$,
  $e^{grid}$ = 0.059 kg CO₂e/kWh. Q13, emissions are reported for every run, including the resilience runs.
  Still for the report: a citation for 0.059.

**Answered by the team (Final Project 7):** Q12, alternative objectives and the non-zero battery test (section above).
