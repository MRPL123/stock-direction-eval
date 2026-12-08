# stock-direction-eval · live demo

Static page for **“Run the signal yourself”** — the interactive version of the
research page *A Signal That Failed Its Own Test*.

The whole demo is a single self-contained `index.html` (CSS, JavaScript and the
63 walk-forward prediction folds are inlined; no server, no network, no build
step). It replays the study's folds and recomputes positions, fees, turnover and
returns for whatever rule / threshold / cost model a visitor picks.

Published at: <https://mrpl123.github.io/stock-direction-eval/>

Source of truth: `stock-direction-eval/web/` (build with `python web/build_demo.py`,
verify with `python web/verify_demo_math.py`).
