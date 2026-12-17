# leoguard-ssa

leoguard-ssa is a Python tool for Space Situational Awareness (SSA) that validates satellite telemetry, calculates orbital altitudes and speeds, renders 2D and 3D trajectory plots, and runs pairwise conjunction screening to detect close approaches.

## Features & Scripts

* **`validate_trajectories.py`** — Checks JSON schema integrity, metadata counts, strictly increasing timestamps, and finite 3D position and velocity vectors.
* **`check_physics.py`** — Computes orbital radius, altitude above Earth (`6378.137 km`), and orbital speed ranges per object.
* **`plot_ground_tracks.py`** — Rotates ECI coordinates to ECEF, splits tracks across the dateline, and saves `ground_tracks.png`.
* **`plot_constellation.py`** — Renders a 3D wireframe Earth and orbital trajectories to `constellation_3d.png`.
* **`check_proximity.py`** — Evaluates pairwise 3D distances across shared timestamps and flags close approaches within a configurable threshold (default `50.0 km`).

## Repository Structure

text
leoguard-ssa/
├── README.md
├── validate_trajectories.py
├── check_physics.py
├── plot_ground_tracks.py
├── plot_constellation.py
├── check_proximity.py
├── data/
│   └── trajectories_stations.json
└── assets/                       # Screenshots & plot outputs
    ├── trajectory.png
    ├── orbital_physics.png
    ├── ground_tracks.png
    ├── constellation_result.png
    └── proximity_result.

Security Engineering Relevance
In security and infrastructure engineering, resilience relies on schema validation, telemetry sanity checks, visibility, and early anomaly detection. Treating incoming trajectory files as untrusted inputs—verifying types, finite non-boolean numbers, and monotonic timestamps before computing physical bounds or firing proximity alerts—mirrors core defensive engineering practices.
Known Limitations & Roadmap
• Interpolate Closest overall approach in check_proximity.py: Add the missing f prefix to the print statement so object names, distance, and timestamp render properly.
• Contextualize Docked/Co-Located States: Shared epochs or docked station modules produce 0.00 km separations under a distance-only threshold; filtering by docked state will help isolate true conjunction risks.
• Add CLI Arguments: Expose --input, --output, and --threshold flags via argparse.

Results & Outputs
Trajectory Validation
![trajectory1](https://github.com/SimonArnold007/leoguard-ssa/blob/main/trajectory1.jpeg)
![trajectory2](https://github.com/SimonArnold007/leoguard-ssa/blob/main/trajectory2.jpeg)
![trajectoryresult](https://github.com/SimonArnold007/leoguard-ssa/blob/main/trajectoryresult.jpeg)

Orbital Physics
![orbitalphysics1](https://github.com/SimonArnold007/leoguard-ssa/blob/main/orbitalphysics1.jpeg)
![orbitalphysics2](https://github.com/SimonArnold007/leoguard-ssa/blob/main/orbitalphysics2.jpeg)
![orbitalphysicsresult](https://github.com/SimonArnold007/leoguard-ssa/blob/main/orbitalphysicsresult.jpeg)

Ground Tracks (2D)
![groundtracks1](https://github.com/SimonArnold007/leoguard-ssa/blob/main/groundtracks1.jpeg
)
![groundtracks2](https://github.com/SimonArnold007/leoguard-ssa/blob/main/groundtracks2.jpeg
)
![groundtracks3](https://github.com/SimonArnold007/leoguard-ssa/blob/main/groundtracks3.jpeg)
![groundtracksresult](https://github.com/SimonArnold007/leoguard-ssa/blob/main/groundtracksresult.jpeg
)

Constellation Orbits (3D)
![constellation1](https://github.com/SimonArnold007/leoguard-ssa/blob/main/constellation1.jpeg)
![constellation2](https://github.com/SimonArnold007/leoguard-ssa/blob/main/constellation2.jpeg)
![constellationresult](https://github.com/SimonArnold007/leoguard-ssa/blob/main/constellationresult.jpeg
)
Proximity Screening
![proxpython1](https://github.com/SimonArnold007/leoguard-ssa/blob/main/proxpython1.jpeg
)
![proxpython2](https://github.com/SimonArnold007/leoguard-ssa/blob/main/proxpython2.jpeg)
![proximityresult](https://github.com/SimonArnold007/leoguard-ssa/blob/main/proximityresult.jpeg
)
