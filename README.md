# Otto Bench: virtual engine lab

An interactive thermodynamics "virtual laboratory" for AME 310 (Fall 2026).
It simulates a **closed-system piston–cylinder** (project category 1) running a
four-stroke **Otto cycle**, from a single cylinder up to a V12, in inline, V and
flat (boxer) layouts.

## Run it

```bash
pip install -r requirements.txt
streamlit run app.py
```

## What it does

* **Tutorial**: an 11-step guided walk-through for people who have never looked
  inside an engine. Each step changes one control on a reference engine and
  shows, live, what the simulator predicts before and after and what it means.
* **Free play**: change engine layout, bore, stroke or displacement, compression
  ratio, rpm, throttle/boost, air temperature, mixture, fuel octane, spark timing,
  burn duration, cooling, ring/valve leakage, battery, rod strength, friction and
  piston mass. Every control has a plain-language "?" help marker. Press START on
  the dashboard to watch the pistons, valves, spark and flame, with live gauges,
  P, T, V traces, a P–V loop, a coolant gauge, and warning lights.
* **Engine layouts**: 15 arrangements (single, parallel twin, V-twin, boxer twin,
  I3, I4, flat-4, I5, I6, 60° V6, flat-6, cross-plane and flat-plane V8, V10,
  V12). Firing order, torque smoothness, shaking forces and main-bearing
  friction all follow from each layout's cylinder angles and crank-pin angles.
* **Failures and warning lights**: overheating (coolant boil / head gasket),
  low compression and misfire, no-crank (weak battery / starter), cranks but
  won't start, stall, thrown or bent connecting rod, knock, over-rev, lean/rich
  mixture, high exhaust temperature and heavy vibration. They light a
  CHECK ENGINE / COOLANT / OIL-ROD / BATTERY / KNOCK / OVER-REV / LOW COMP
  cluster and list fault codes with what they mean and how to fix them.
* **Challenges**: 11 engineering challenges (6 core, 5 advanced). An automated
  audit checks that none can be beaten by loading a preset and moving a single
  control, and the test suite stores one known solution for each.
* **Engine Builder**: a parts puzzle. Pick a block, crankshaft, rods, pistons,
  heads and induction that physically fit (bore match, crank family, stroke
  clearance, deck-height stack-up), which sets displacement and compression ratio,
  then meet a customer order such as a 350 hp small-block V8.
* **Compare**: save two setups and compare pressure, temperature, mass, volume,
  energy transfer, work, efficiency and power.
* **Validation**: numerical solver vs the closed-form Otto cycle, energy and
  mass conservation, step-size convergence, torque/work consistency.
* **Theory**: governing equations and modeling assumptions.

## Code layout

| File | Purpose |
| --- | --- |
| `engine_sim/properties.py` | Ideal-gas air properties, constant or variable cp |
| `engine_sim/geometry.py` | Slider-crank kinematics, cylinder volume, wall area |
| `engine_sim/layouts.py` | Engine layouts: firing order, balance, bearing friction |
| `engine_sim/combustion.py` | Wiebe heat release, fuel energy, knock model |
| `engine_sim/cycle.py` | First-law ODE solved with RK4 over crank angle |
| `engine_sim/analysis.py` | Performance, engineering notes, validation |
| `engine_sim/health.py` | Cooling, compression test, starting, rod loads, fault codes |
| `engine_sim/missions.py` | Challenge definitions and grading |
| `engine_sim/parts.py` | Engine Builder parts, fit rules and levels |
| `engine_sim/presets.py` | Defaults, preset engines, slider ranges |
| `ui/dashboard.py`, `ui/dashboard.html` | Animated gauge dashboard with warning lights |
| `ui/plots.py` | Plotly result figures |
| `ui/help_text.py` | Plain-language help for every control |
| `ui/tutorial.py` | Tutorial steps |
| `app.py` | Streamlit interface |
| `tools/check_missions.py` | Challenge audit (`audit`) and solution search (`solve`) |
| `tools/check_builder.py` | Lists which part sets fit and win each builder level |
| `tests/` | `python -m pytest tests` |

The thermodynamic model (`engine_sim/`) is independent of the interface (`ui/`, `app.py`).
