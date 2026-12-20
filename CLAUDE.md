# CLAUDE.md

## What this is

Partial code release for the ICRA 2025 paper "Uncertainty-Aware Probabilistic Risk
Quantification of SOTIF for Autonomous Vehicles" (Yao, Huang, Liu, Han, Lin, Duan;
DOI 10.1109/ICRA55743.2025.11127514). Only the **deterministic (stage 1) risk field**
is released: each vehicle carries an anisotropic Gaussian "torus" risk field along its
predicted arc (look-ahead time 2.75 s), and the fields of all vehicles in a frame are
summed and drawn over the road image of the highD dataset. The stage 2
uncertainty-aware probabilistic method (trajectory prediction, risk distribution,
comparison with THW/TTC) is marked "Coming soon" in the README and is not in the repo.

## Layout

- `risk.py` - risk-field primitives (`Gaussian_3d_torus_*`: turning radius, arc length,
  height `a`, widths `sigma1/2`, field value `z`); `field_distribution()` helper.
- `record.py` - `Record(iRecord)`: loads `data/highD/<NN>_tracks.csv`, `_tracksMeta.csv`,
  `_recordingMeta.csv`; `draw_frame_risk(frame)` sums the fields of all vehicles on a
  0.2 m grid (1000 x 100 m) and saves `output_example/<frame>.png` **relative to the
  current working directory**; `calculate_risk(ego, frame)` returns the sum of one
  vehicle's field.
- `quick_run.py` - renders frame 11003 of recording 01.
- `data/highD/` - recording 01 of highD (bundled, ~104 MB; `01.pickle` is not used by the code).
- `output_example/` - the authors' reference renders of frames 1 and 11003.

## Build / run (no Docker)

    pip install -r requirements.txt    # Python 3.8
    python quick_run.py                # writes output_example/11003.png (overwrites the reference)

## Docker

    docker build --progress=plain -t osrr/idslab-autosec__risk_uncertainty:demo .
    docker run --rm --cpus=3 -e NVIDIA_VISIBLE_DEVICES=void osrr/idslab-autosec__risk_uncertainty:demo

`Dockerfile` (python:3.8-slim-bookworm, pinned requirements, non-root user) runs
`docker/run_demo.py`: renders frames 1 and 11003 into a temporary directory (or
`DEMO_OUT`), compares each with the reference PNG (same size, mean absolute RGB
difference < `DEMO_MAX_DIFF`, default 5.0), prints per-vehicle field sums and
`[demo] RESULT: PASS|FAIL`. CPU only, about 15 s.
