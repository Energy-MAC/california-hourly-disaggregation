# California Hourly Disaggregation

Substation-level hourly electricity load for California, built for capacity-expansion
planning research.

## At a glance

- **Question.** Public load projections (IEPR, RESOLVE, ReEDS) give statewide or regional
  totals, but nodal planning models need to know which bus carries the load, hour by hour.
- **Approach.** Place those projections at 1,347 real PG&E, SCE and SDG&E substations, then
  on the 8,870 buses of the California Test System (CATS). Every method conserves the
  statewide total in every hour, so methods differ only in *where* load goes.
- **Headline result.** The stochastic method, validated on EIA-930 data for 2015–2025,
  recovers substation load ranges with a median error of 1.1% and tracks hourly totals
  with 0.40% error ([Validation](#validation)).
- **Status.** Outputs are used in capacity-expansion studies at UC Berkeley; a working
  paper on how the placement method changes dispatch, prices and deliverability is in
  preparation.

| Stochastic draws at one substation (2024) | Nearest-bus assignment on CATS |
|---|---|
| ![50 stochastic draws of daily load at one PG&E substation, inside the utility's monthly load range](data/figures/load_projection/stochastic/clt_eia930_year/frame_09_k050.png) | ![Voronoi cells of 1,861 candidate CATS buses with substations colored by utility](data/figures/load_projection/nodal/CATS/voronoi.png) |

## Motivation

Capacity-expansion models of California typically run on **unrealistic network
topologies** — too many nodes, many of which are not real substations — driven by
**unrealistic loads** that were never resolved below the balancing-authority or regional
level. This project builds a reproducible routine to fix both halves of that problem:

1. **Identify real California substations** from authoritative public sources (the three
   major IOUs' own data, cross-referenced and validated against the CEC's statewide
   substation inventory), producing a defensible set of *real nodes* with coordinates,
   voltages, and hourly load profiles.
2. **Disaggregate** projected California / regional load (from EIA-930, IEPR, RESOLVE,
   ReEDS) down to those substations, and **map the result onto an external test system's
   nodes** (e.g. CATS), so capacity-expansion research can run on realistic topologies and
   realistic loads.

**Scope and honesty.** Future substation loads cannot be validated — no ground truth for a
2040 grid will exist until 2040. The aim is a **defensible, realistic** model, and
principled **stylization** is allowed. We validate what *can* be validated (historical
reconstruction, internal consistency, cross-source agreement) and are explicit throughout
about where a number is a proxy rather than a certified forecast. This target audience is
an academic open-source publication, so every assertion is reproducible from the scripts
here.

## What this produces

| Deliverable | What it is | Where |
|-------------|-----------|-------|
| **Substation dataset** | 1,347 IOU substations (PGE 670 · SCE 578 · SDGE 99) with coordinates, high-side voltage, DER attributes, and month×hour load-percentile profiles | `data/processed/substations/` |
| **Approach 1 — proportional weights** | Deterministic disaggregation that conserves the regional total at every hour | `data/processed/load_projection/projections/` |
| **Approach 2 — stochastic** | Monte Carlo per-substation draws with correct marginals + a CAISO-tied common factor | same |
| **Approach 3 — coordinate-free proportional** | Disaggregation onto a node system we have **no coordinates for**, proportional to supplied seasonal node levels | `data/processed/load_projection/approach3/` |
| **Nodal mapping** | Substation loads assigned to an external test system's demand buses (CATS by default) | `data/processed/load_projection/nodal/` |
| **External deliverable packages** | Shareable zips for outside users — hourly nodal load, reference tables and a standalone README | `deliverables/` (gitignored) |

## Documentation

The README is the overview and carries the headline methodology and results. Detailed
reference lives in [`docs/`](docs/):

| Document | Contents |
|----------|----------|
| [docs/stochastic_model_spec.md](docs/stochastic_model_spec.md) | Approach 2 model derivations, optimization view, estimation, rolling-window calibration theory |
| [docs/approach1_weights.md](docs/approach1_weights.md) | Approach 1 chains, parameters, output files, run commands |
| [docs/approach2_stochastic.md](docs/approach2_stochastic.md) | Approach 2 scripts/params/outputs/figures + extended calibration discussion |
| [docs/approach3_proportional.md](docs/approach3_proportional.md) | Approach 3 coordinate-free proportional disaggregation — slack-absorption algebra, the feasibility theorem, negative-level modes, the base/subname axis |
| [docs/nodal_mapping.md](docs/nodal_mapping.md) | Nodal assignment rules, voltage-aware mode, coverage gaps, hybrid top-up, ReEDS/statewide validation |
| [docs/genx_rescale.md](docs/genx_rescale.md) | GenX demand rescaling — the three allocation families (county-first, stochastic pool, envelope hold), the α/β splits, the four-way map axis, conservation, month-hour weighting |
| [docs/genx_runbook.md](docs/genx_runbook.md) | **Runbook** — the 25 allocations, every command in order, cluster handoff, and where each output lands |
| [docs/genx_comparison.md](docs/genx_comparison.md) | Comparing GenX runs across allocations — cost/price/power/energy divergence metrics, GenX output inventory |
| [docs/ml_cookbook.md](docs/ml_cookbook.md) | Reusable ML methodology + cold-start substation imputation |
| [docs/deliverables.md](docs/deliverables.md) | Packaged external deliverables — hard rules, the RESOLVE-2035-at-CATS package, target construction, measured divergence between variants |
| [docs/data_sources.md](docs/data_sources.md) | Per-source detail, substation coverage, CEC reference & audit, SMUD/CAISO POI |
| [docs/data_pipeline.md](docs/data_pipeline.md) | Scrape → process → validate commands, column dictionaries, timezone/DST conventions, data-quality notes |
| [docs/statewide_forecast_sources.md](docs/statewide_forecast_sources.md) | RESOLVE, ReEDS, IEPR; BTM treatment by source; RESOLVE-vs-IEPR framework; EIA CA8; peak-hour alignment |

## Setup

Built and verified on **Python 3.14** in a repo-root virtual environment. The pins
in `requirements.txt` are resolved against that interpreter — several (pandas 3.x,
numpy 2.4, pyarrow 24) will not resolve on an older Python, so create the venv from
a 3.14+ interpreter rather than reusing a system or conda base environment.

```bash
python -m venv .venv                 # must be Python 3.14+
.venv\Scripts\activate          # Windows;  source .venv/bin/activate on macOS/Linux
pip install -r requirements.txt
python -c "import geopandas; print(geopandas.__version__)"   # smoke test
```

**Activate the venv before running anything.** The geospatial stack (geopandas,
shapely, pyproj, pyogrio) lives only there; on Windows install it with pip inside
the venv rather than into a conda base environment, where the GDAL/GEOS/PROJ
binaries are the usual source of a failed install.

An `EIA_API_KEY` (free at <https://www.eia.gov/opendata/>, in a repo-root `.env`) is
needed only for the direct EIA API scraper; the recommended PUDL path needs no key.

## Pipeline at a glance

```
scrape raw sources  →  process into unified substation + forecast tables  →
rank substations  →  disaggregate (Approach 1 or 2)  →  map onto external nodes
```

Full commands and column dictionaries: [docs/data_pipeline.md](docs/data_pipeline.md).
Data-source descriptions: [docs/data_sources.md](docs/data_sources.md).

---

# Load Projection Methodology

Disaggregates projected California statewide/regional load into substation-level hourly
forecasts. Two approaches, plus a shared substation ranking and a downstream nodal mapping.

## Substation rankings (shared prerequisite)

`scripts/load_projection/shared/rank_substations.py` ranks all substations at four temporal
levels (annual, monthly, hourly, month-hour) and three percentiles (`min_load` ~10th,
`max_load` ~90th, `avg_load`). Run once before any disaggregation.

**Rank stability** (Spearman r vs the annual `max_load` ranking, 1,337 ranked substations —
the 10 with an all-NaN or zero-width envelope are excluded):
max-load orderings are very stable (monthly r 0.987–0.994, hourly 0.991–0.997, month-hour
0.934–0.985); min-load varies more at off-peak month-hours (hourly r ≥ 0.832, month-hour
≥ 0.651). Outputs: `data/processed/load_projection/rankings/` + a rank-correlation heatmap.

```bash
python scripts/load_projection/shared/rank_substations.py
```

## Approach 1 — Proportional participation weights

Each substation gets a **participation weight** = its share of its region's total load at a
chosen percentile and temporal resolution; projected regional load × that weight gives the
substation forecast. It **conserves the regional total at every hour** but does not model
substation-specific growth or changing shapes.

```
weight[s, m, h] = max(load_col[s, m, h], 0) / Σ_{j∈Region} max(load_col[j, m, h], 0)
substation_load[s, t] = regional_load[region(s), t] × weight[s, month(t), hour(t)]
```

Two chains: **ReEDS** (p-region → county → substation, two-stage) and **IOU** (IEPR/RESOLVE
→ substation, single-stage). Chain weights sum to 1.0 per region at every cell.
Full parameters, output files, and validation: [docs/approach1_weights.md](docs/approach1_weights.md).

```bash
python scripts/load_projection/approach1/disaggregate_reeds.py
python scripts/load_projection/approach1/disaggregate_iou.py --source iepr
python scripts/load_projection/approach1/disaggregate_iou.py --source resolve
```

## Approach 2 — Stochastic conditional disaggregation

Disaggregates a CAISO-total hourly series into per-substation **Monte Carlo draws** rather
than deterministic weights. Each substation's load within a (month, hour_pst) cell is a
random variable whose distribution (normal or uniform) is exactly identified by the utility
10th/90th-percentile envelopes; a per-cell common factor tied to CAISO's standardized
within-cell deviation `z(t)` makes substations move together, so the simulated total tracks
`F · s(c) · y(t)` while every substation retains its full envelope variability. It does not
model substation-specific factor loadings (uniform correlation within a cell — substation
time series are confidential) and does not truncate negative loads (real BTM reverse flows).

```
z(t)    = (y(t) − ȳ_c) / sd_c                          # CAISO standardized within its cell
m_s(t)  = μ_s + σ_s · √ρ(c) · z(t)                      # conditional mean
L_s(t)  = (F/F*) · [ m_s(t) + σ_s · √(1−ρ(c)) · ε_s ]   # normal-family Monte Carlo draw
uniform family: same W = √ρ·z + √(1−ρ)·ε through a Gaussian copula

s(c) = implied_f(c) / F*     # empirical 288-value IOU-share shape (mean 1); duck-curve-like
ρ(c) = min(1, (implied_f(c)·sd_c / Σσ_s)²)   # F-invariant common-factor share
ε_s  = one draw per substation-day (persistent within day)
```

Estimated from EIA-930 CISO 2015–2025: **F\* = 0.7361** (annual IOU energy share of CAISO),
s(c) ∈ [0.78, 1.20], ρ(c) median 0.231.

The **envelope input is pluggable, the model is not.** `μ` and `σ` are the exact solution of
`L_k = μ + σ·Φ⁻¹(p_k)` for any set of percentiles — the two-quantile closed form above is the
K=2 case, reproduced bit-for-bit — and a cell is whatever `--cells` says (`monthhour` default,
down to `halfyear`, or a custom calendar). That lets an input carrying a single load value per
node per season enter the same model unchanged. One percentile does not identify `σ`, so
`--sigma-source` supplies it; the run reports ρ(c) and P(L<0) because a σ taken from the spread
of loads *across* units measures inequality that `μ` already carries. Normal family only —
uniform is frozen at the legacy settings.

Full model theory, including the "Generalized envelope input" section:
[docs/stochastic_model_spec.md](docs/stochastic_model_spec.md); scripts/params/outputs/figures
and the extended calibration discussion: [docs/approach2_stochastic.md](docs/approach2_stochastic.md).

```bash
python scripts/load_projection/approach2/estimate_stochastic.py
python scripts/load_projection/approach2/generate_stochastic.py --validate
```

### Validation

> **This is the table to present.** Detailed reading guide in
> [docs/approach2_stochastic.md](docs/approach2_stochastic.md).

**Validation — EIA-930 2015–2025 (native z, F = cal, 5 draws).** Three checks: (i) per-cell
total q10/q90 error, (ii) per-substation envelope recovery, (iii) hourly tracking.

| Check | normal | uniform |
|-------|--------|---------|
| (i) per-cell total q10/q90 error | median 0.16% / max 0.75% | median 0.22% / max 1.26% |
| (ii) envelope recovery (width-normalized, 375,906 sub-cells) | median 1.1%, p95 3.3% | median 2.4%, p95 4.0% |
| (iii) hourly tracking relRMSE / bias | 0.40% / +0.002% | 0.78% / +0.013% |

Mean simulated total **164.3 TWh/yr = F\* × CAISO mean (~223 TWh/yr)**, annualized over the
ten complete calendar years (2016–2025; 2015 is a partial summer-skewed stub).

These three checks are the whole validation burden, and that is deliberate. **This model is
not a forecast.** It takes a load series that is already known — a historical record, or a
scenario someone else produced — and answers *where on the network that load sits*. So the
questions that matter are internal consistency ones: does each substation reproduce its own
measured envelope (ii), do the per-cell totals come out right (i), and does the sum track the
series being disaggregated (iii). Whether the model would predict *next year's* load is not
a question this project asks.

For the GenX experiment F\* is recalibrated on the demand actually being disaggregated
(F\* = 0.841 on the CATS control weeks, vs 0.7361 on the EIA-930 record) — the same principle:
calibrate against the load you are splitting up, take nothing from elsewhere except the
substations' own envelopes.

> **Legacy.** An earlier line of work treated calibration recency as a tunable
> hyperparameter — rolling-origin cross-validation, a decay-half-life grid search, and
> out-of-sample scoring against a RESOLVE-derived target. That work is preserved but is
> **not part of the method**, because it answers a predictive question this project does not
> pose. Tables, findings, and the still-functional `--calibration-window` / `--decay-halflife`
> knobs (both default off) are in
> [docs/approach2_stochastic.md → Legacy](docs/approach2_stochastic.md#legacy--calibration-recency-and-out-of-sample-behaviour).

## Approach 3 — Coordinate-free proportional disaggregation

Approaches 1 and 2 both end up on a node system through the nodal map, which needs
coordinates. Approach 3 is for the case where **the target node system's coordinates are
not available at all** — the county layer, ReEDS county weights and the nodal map are then
all structurally unreachable, so the allocation can only be proportional to the node levels
the source supplies.

Input is a node table carrying two dimensionless, possibly negative levels per node
(`winter_load`, `summer_load`), optionally two-level (`base_id` groups sibling `node_id`s),
plus a **supplied** `base_id → substation_name` edge list that lets a node borrow an hourly
shape from our utility envelopes.

With `Y(c)` the target's energy in month-hour cell `c` and blocks MayOct / NovApr:

```
s_n(c) = l_n(b) · shape_n(c)        shape_n has Y-weighted block mean exactly 1
M(c)   = Σ over mapped of s_i(c)    R(c) = 1 − M(c)
unmapped j:  s_j(c) = R(c) · L_j(b) / Σ over unmapped L(b)
```

`Σ_n s_n(c) = 1` is an algebraic identity, so the statewide total is conserved exactly
every hour — in float and at printed precision. And because `R`'s own Y-weighted block mean
is exactly `Λ_U`, **every node, mapped and unmapped, receives exactly its input share of
each half-year's energy**. What unmapped nodes give up is *shape*, not energy.

Two properties worth knowing before using it:

- **The shape normalization must be target-energy-weighted.** The unweighted cell mean
  (which `external_loads.normalized_shapes` uses, correctly, in its own context) is off by
  0.1242 pp here, and the error is absorbed silently by the slack.
- **Feasibility is a theorem, not a bug.** When the unmapped share `Λ_U` is small relative
  to the mapped fleet's shape dispersion, no construction satisfies per-cell conservation,
  exact seasonal energy and bounded unmapped shapes at once. The guard names a ladder:
  `--shape-common strip` (free — amplification 1.293 → 1.018), `--shape-source flat`
  (provably safe), `--conserve renorm` (keeps shape, drops exactness).

```bash
python scripts/load_projection/approach3/build_proportional_nodal.py     --nodes nodes.csv --mapping mapping.csv --target resolve --year 2035 --weather-year 2012
python scripts/load_projection/approach3/test_approach3.py            # guards
python scripts/load_projection/approach3/doc_numbers.py --sections C  # feasibility matrix
```

Full detail, the four negative-level modes, the base/subname axis and per-sibling
stochastic draws: [docs/approach3_proportional.md](docs/approach3_proportional.md).

## Nodal mapping — projecting substation loads onto an external test system

`scripts/load_projection/nodal/map_loads_to_nodes.py` assigns each projected substation's
load to the nearest **demand-eligible** node of an external system (CATS by default). This
is the capacity-expansion payoff: real substation loads land on the test model's own buses.
Rules in brief — nearest candidate node, ties within `--tie-tol-km` shared equally,
candidates filtered to buses the target model actually loads, ReEDS synthetic substations
split across their county, voltage-aware matching available via `--voltage-mode restrict`.

**CATS result:** 1,336 real substations + 4 synthetic → **1,071** distinct buses receive
load; real-substation distance median **0.13 km** (p95 19.8 km); totals conserved. Full
rules, voltage validation, coverage gaps, hybrid top-up, and the ReEDS/statewide validation
numbers: [docs/nodal_mapping.md](docs/nodal_mapping.md).

```bash
python scripts/load_projection/nodal/map_loads_to_nodes.py --system CATS \
    --apply data/processed/load_projection/projections/stochastic__eia930__normal__Fcal__native/substation_annual_mwh.csv
```

## GenX demand rescaling — spatial redistribution at fixed statewide load

The `genx/` scenario tree (28 GenX cases: 7 renewable weather years × 4 seasons, each a
168-hour representative week over 8,870 CATS buses) is treated as a **control**.
`scripts/load_projection/genx/rescale_genx_demand.py` rewrites how that demand is split
across buses using this project's disaggregation + nodal-assignment methods, while holding
the statewide total in **every hour exactly fixed** — so a downstream GenX comparison
isolates *where* load sits from *how much* there is.

Run tag `genx__{weights}__{map}__{alloc}__{level}`. Three allocation families:

- **County-first** (`--weights reedsco`, primary): each county receives its ReEDS
  *share* of the statewide total (normalized weights — ReEDS load levels cancel), then
  splits it internally — a fraction α to its *uncovered* buses as an equal split, the
  rest to its substation buses in proportion to their **max-load envelope**. County
  totals are exact by construction. `--alpha ratio` (α = u/n) loads every bus;
  `--alpha 0` loads substation buses only.
- **Stochastic pool** (`--weights stoch`): sweeps a pool of load off the network and
  deals it back in proportion to Approach 2's **per-cell** output, so county totals
  *emerge*. Always per-cell (`--level monthhour` mandatory — every Approach 2 parameter
  is estimated per (month, hour) cell; a static stochastic run collapses to a rescaled
  envelope midpoint). F\* is recalibrated on the CATS demand itself: **0.841** vs
  0.7361 on EIA-930 history.
- **Envelope hold** (`--weights env`): re-splits only the load the control places on
  buses we have substations for, by the substations' own measured envelopes — the
  minimum-intervention lower bound. No ReEDS, no projection model.

The `map` axis varies how substations attach to CATS buses: nearest node (`prox`),
CEC-lineage **identity matching** (`nameprox`: 80.6% of substations matched to the very
bus built from their CEC record; median assignment distance 0.065 km vs 0.133 km),
**transportation-LP catchments** (`catch`: every candidate bus assigned to a substation
and every bus stays loaded; totally unimodular, solved to integrality in ~1 s), and the
combination (`namecatch`).

**Status:** conservation is exact — every run-season of all 25 runs shows zero deviation
in printed hourly statewide totals, and `--weights control` reproduces the controls
byte-for-byte. Full methodology: [docs/genx_rescale.md](docs/genx_rescale.md); every
quoted number is recomputable via `scripts/load_projection/genx/doc_numbers.py`.

**Measured input-side divergence** (vs the CATS-native control, mean over the four
seasonal weeks; full 24-row table in [docs/genx_comparison.md](docs/genx_comparison.md)):

| Allocation (prox map) | Energy relocated (bus) | (county) | Buses loaded |
|---|---|---|---|
| county-first, α = u/n (static / monthhour) | 49.7% | **14.41%** | 3,762 |
| county-first, α = 0 (static / monthhour) | 58.6% | **14.41%** | 1,177 |
| stochastic Way 1 top-off, per-cell | 43.8% | 14.20% | 3,107 |
| stochastic Way 1, per-cell | 47.8% | 17.48% | 1,691 |
| stochastic Way 2 (narrow), per-cell | 20.5% | 7.74% | 2,468 |
| envelope hold (static / monthhour) | 20.3% / 20.7% | 7.7% / 8.3% | 2,467 |

County-level relocation is **pinned at 14.41% for every county-first run** — including
all map variants — while the stochastic county figure *emerges* (7.7–17.8%, rising
under catchment maps where the sweep reaches the whole network). `env hold` vs
`stoch w2` (20.3% vs 20.5%, support overlap 0.999) isolates the weighting method with
scope held fixed. Draw-to-draw spread is ≤0.06 pp at bus level. Bus-level movement runs
3–4× the county figure: the methods agree on *where in California* load is and disagree
on *which bus* carries it — exactly the disagreement a nodal model can resolve and a
zonal one cannot. Candidate buses are the 3,168 real substations plus the **610
`AddedNode` buses CATS itself loads**; the 5,089 zero-load AddedNodes are excluded.
CATS loads only 2,471 of those 3,778, so **1,307 pool buses sit at zero in the
control** — which is why full redistribution can raise the loaded-bus count while a
hold never can. A hold re-allocates **53.8%** of state energy and leaves **46.2%** on
buses no IOU substation reaches (LADWP/SMUD/IID and the loaded AddedNodes).

**The candidate pool differs between the experiment and the deliverables — deliberately.**
The allocation experiment above admits **every real substation bus** (3,778; 3,769 inside a
county polygon), on the rule that a substation the reference model happens to leave unloaded
is still somewhere a method may legitimately place load. There, that latitude *is* the
treatment: the question being asked is where load may sit, so excluding valid locations would
constrain the very thing under test. The external deliverable packages instead restrict to the
**2,467** buses the reference system itself loads, because an outside user inherits our
placement decisions without being able to audit them, and for the equal-split (uncovered) pool
there is no measurement justifying load at a bus CATS never loads. The gap between the two is
the **1,307 `Type='Substation'` buses that sit at zero in CATS's own demand table**.

Both pools are reachable from either side (`pool` = `all` | `cats_loaded`), and each side's
default path is byte-identical to what it produced before the option existed — so this is a
stated choice about what each artifact is *for*, not an inconsistency between them. Detail:
[docs/deliverables.md](docs/deliverables.md).

Metric definitions and the GenX output inventory:
[docs/genx_comparison.md](docs/genx_comparison.md).

```bash
python scripts/load_projection/genx/rescale_genx_demand.py --weights reedsco --alpha ratio --level monthhour
python scripts/load_projection/genx/rescale_genx_demand.py --weights stoch --level monthhour --stoch-gate 0.30 --stoch-topoff equal
python scripts/load_projection/genx/materialize_genx_cases.py \
    --run-tag genx__stoch__prox__w1g30top-mean__monthhour --cases p5,p6,p12,p13,p19,p20,p26,p27 --enable-outputs
python scripts/load_projection/genx/compare_genx_demand.py
```

## Machine-learning prediction cookbook (legacy)

> **Legacy — not part of the method.** This project measures the impact of
> *disaggregating a known load*, not of predicting an unknown one, so a supervised
> prediction problem sits outside the question being asked. The code and findings are
> kept (they are self-contained and the negative result is informative), but nothing in
> the disaggregation, nodal, or GenX pipelines depends on them.

A reusable, leakage-safe ML methodology (`src/ml/`) — **not** a disaggregation approach —
whose first application predicts per-cell substation load, and whose imputable configuration
motivates cold-start profile imputation for unscraped substations. The honest headline:
structural features recover a substation's *shape* but not its *magnitude*
(explanatory skill ≈0.37 → imputable ≈0.06) — which is itself the reason imputed profiles
were never wired into the projection pipeline. Full detail:
[docs/ml_cookbook.md](docs/ml_cookbook.md).

---

# Data Sources

Compact summary; full per-source detail in [docs/data_sources.md](docs/data_sources.md)
(historical/substation) and [docs/statewide_forecast_sources.md](docs/statewide_forecast_sources.md)
(forecasts).

| Source | Scope | Load definition | Horizon | Role |
|--------|-------|-----------------|---------|------|
| **EIA-930** (PUDL) | 8 CA BAs | Net-of-BTM (metered) | 2015– | Historical ground truth |
| **Utility IOUs** (PGE/SCE/SDGE) | Distribution substations | Net-of-BTM at the substation meter | Historical monthly | Substation profiles + attributes |
| **CEC Substation DataPull 2026** | Statewide | n/a (location inventory) | — | Authoritative substation reference (basin/CATS successor) |
| **IEPR** | PGE+SCE+SDGE+VEA | `BASELINE_NET_LOAD` (net) / `BASELINE_CONSUMPTION` (gross) | 2024–2050 | Policy forecast |
| **RESOLVE** | PGE+SCE+SDGE+IID+LDWP+NCNC | Gross (BTM on supply side) | 2024–2045 | IRP optimization target |
| **ReEDS** | CA counties → p8–p11 | Net (IRA_low projected; actual historic) | 2020–2050 / 2016–2023 | Long-run capacity planning |

**Substation profiles are net-of-BTM at the meter**, so pair them with net statewide
targets (EIA-930, IEPR `BASELINE_NET_LOAD`, RESOLVE derived net), not gross. The evidence
and the full source-by-source gross/net breakdown are in
[docs/statewide_forecast_sources.md](docs/statewide_forecast_sources.md) → "BTM Solar
Treatment by Source".

**Substation coverage:** 1,347 cleaned IOU substations (PGE 670 · SCE 578 · SDGE 99); **1,346 of 1,347 have a coordinate** —
only `Autobody` lacks one, and it has no load data at all (11 formerly-unplaced SCE sites were
hand-researched into `data/substationCoordinateOverrides.csv`; provenance and the one uncertain
placement are documented in [docs/nodal_mapping.md](docs/nodal_mapping.md)). The CEC 2026 DataPull cross-references 1,315 of them and confirms CATS is
fully contained in the CEC lineage (all 3,171 CATS buses match within 2 km), so CEC can
replace basin as CATS's coordinate source — the basis for realistic nodes. Details, the
coverage table, and the reverse-gap audit (CEC lists ~2,000+ load-eligible IOU substations
we have not scraped) are in [docs/data_sources.md](docs/data_sources.md).

---

# Repository Structure

```
california-hourly-disaggregation/
├── data/
│   ├── raw/                     # Downloaded source data (gitignored)
│   └── processed/               # Unified substation, forecast, and projection outputs
├── docs/                        # Detailed methodology & reference (see Documentation above)
├── notebooks/                   # EIA interchange consistency checks
├── scripts/
│   ├── data/                    # Ingestion, processing, validation — organised by source
│   └── load_projection/         # shared / approach1 / approach2 / nodal / checks / ml
├── src/
│   ├── data/                    # Scraper & processing library modules
│   └── load_projection/         # Projection library (weights.py, stochastic.py) + src/ml/
├── requirements.txt
└── README.md
```

Conventions in one line: all processed outputs use **fixed PST (UTC−8), hour-beginning,
hours 0–23**. The full timezone/DST table, per-file conversions, and data-quality notes are
in [docs/data_pipeline.md](docs/data_pipeline.md).
