# leoguard-ssa
leoguard-ssa is a Python tool for space situational awareness that validates satellite telemetry, calculates orbital altitudes and speeds, renders 2D and 3D trajectory plots, and runs pairwise conjunction screening to detect close approaches.
leo-guard/
├── README.md
├── validate_trajectories.py
├── check_physics.py
├── plot_ground_tracks.py
├── plot_constellation.py
├── check_proximity.py
├── ground_tracks.png             # Generated 2D ground-track plot
├── constellation_3d.png          # Generated 3D constellation plot
└── data/
    └── trajectories_stations.json
Leo-guard: Multi-Object Orbital Validation, Physics Checks, Visualization & Proximity Screening
Project Overview
leo-guard is a Python-based Low Earth Orbit (LEO) telemetry validation, orbital physics inspection, 2D/3D trajectory visualization, and close-approach screening tool. Built on a Linux workstation (~/leo-guard) with Python standard library modules (json, math, itertools, datetime, pathlib) and matplotlib, it ingests data/trajectories_stations.json to verify data integrity, inspect altitude and orbital speed envelopes, generate ground-track and 3D orbital plots, and evaluate pairwise object separations over time.

Architecture & Scripts
Here is how the five core scripts in ~/leo-guard fit together:
• validate_trajectories.py
• Loads data/trajectories_stations.json and unwraps a top-level dict or single-element list of dicts.
• Checks metadata counts (satellite_count, sample_count) and per-satellite fields (name/object_name, norad_id/norad_cat_id, and samples/states/trajectory).
• Validates string timestamps (timestamp_utc, timestamp, or epoch) for presence and strictly increasing order, and verifies finite 3-element numeric (int/float, excluding bool) position (pos_km/position_km/r_km) and velocity (vel_km_s/velocity_km_s/v_km_s) vectors.
• Prints a validation summary (Satellites, Total samples, Frame, Issues) and up to 25 issues.
• check_physics.py
• Implements check_orbital_physics() using EARTH_RADIUS_KM = 6378.137 and DEFAULT_PATH = Path("data/trajectories_stations.json").
• Computes orbital radius (r = \sqrt{x^2 + y^2 + z^2}), altitude above Earth's surface (r - \text{EARTH\_RADIUS\_KM}), and orbital speed (\Vert{}\mathbf{v}\Vert{} = \sqrt{v_x^2 + v_y^2 + v_z^2}) for each valid 3D pos_km and vel_km_s sample.
• Prints formatted altitude ranges (min .. max km) and speed ranges (min .. max km/s) per object labeled with its NORAD ID.
• plot_ground_tracks.py
• Defines EARTH_RADIUS_KM = 6378.137, OMEGA_EARTH_RAD_S = 7.2921150e-5, DEFAULT_PATH = Path("data/trajectories_stations.json"), and OUTPUT_PATH = Path("ground_tracks.png").
• Parses numeric or ISO-8601 timestamps via _parse_timestamp_sec(), computes Earth rotation angle \theta = \omega_{\oplus}(t - t_0), and converts ECI coordinates to geocentric latitude and longitude via _eci_to_lat_lon().
• Uses _split_dateline() to break plotted segments whenever longitude jumps exceed 180.0 degrees so tracks do not draw horizontal streaks across the map boundary.
• Renders each satellite's ground track (linewidth=1.3) on a 12x6 figure (Longitude (deg) from -180 to 180, Latitude (deg) from -90 to 90) with dashed gridlines and legend, saving to ground_tracks.png at 150 DPI.
• plot_constellation.py
• Uses EARTH_RADIUS_KM = 6378.137, DEFAULT_PATH = Path("data/trajectories_stations.json"), and OUTPUT_PATH = Path("constellation_3d.png").
• Draws a 3D latitude/longitude wireframe Earth (u_steps = 36, v_steps = 18) and plots each object's 3D pos_km trajectory (linewidth=1.4) plus final position marker (s=35) with equal axis bounds (max_extent = EARTH_RADIUS_KM * 1.25).
• check_proximity.py
• Reads data/trajectories_stations.json with a default threshold of THRESHOLD_KM = 50.0.
• Indexes 3D pos_km samples by timestamp (t_s, falling back to time_s or sample index), calculates pairwise 3D Euclidean distances (_distance_km()) across shared timestamps for all unique pairs, prints per-pair minimum separations, tracks the closest overall approach, and flags alerts within the threshold.
Build & Verification Log
Iterative editing in nano and CLI execution on ~/leo-guard verified every stage of the pipeline:
• Trajectory Validation (validate_trajectories.py): Running python validate_trajectories.py reported Validation | Satellites: 11 | Total samples: 1331 | Frame: TEME | Issues: 0, confirming clean TEME state vectors and monotonic timestamps across the dataset.
• Orbital Physics Inspection (check_physics.py): After fixing a NameError (altitude_km vs. altitudes_km), python check_physics.py printed altitude and speed envelopes across all 11 tracked objects and NORAD IDs (ISS (ZARYA), POISK, ISS (NAUKA), and PROGRESS-MS 34 at 406.0 .. 426.1 km / 7.646 .. 7.67 km/s; CSS (TIANHE), CSS (WENTIAN), CSS (MENGTIAN), and TIANZHOU-10 at 380.0 .. 396.4 km / 7.666 .. 7.69 km/s; SZ-21 MODULE at 238.0 .. 246.9 km / 7.754 .. 7.77 km/s; DUPLEX at 314.5 .. 324.4 km / 7.706 .. 7.72 km/s; KNACKSAT-2 at 294.7 .. 303.2 km / 7.719 .. 7.73 km/s).
• 2D Ground Track Plotting (plot_ground_tracks.py): Running python plot_ground_tracks.py completed cleanly and generated ground_tracks.png.
• 3D Constellation Plotting (plot_constellation.py): Fixed a NameError (lens \rightarrow len) while filtering 3D pos_km vectors, after which python plot_constellation.py generated constellation_3d.png.
• Proximity Screening (check_proximity.py): Running python check_proximity.py evaluated pairwise distances across station modules and spacecraft—including POISK, PROGRESS-MS 34, TIANZHOU-10, ISS (NAUKA), CSS (TIANHE), CSS (WENTIAN), CSS (MENGTIAN), SZ-21 MODULE, DUPLEX, and KNACKSAT-2—reporting per-pair minimum distances (such as 352.61 km at t=13 for SZ-21 MODULE <-> KNACKSAT-2 and 0.01 km at t=67 between TIANZHOU-10 and CSS modules) and flagging 1452 samples within 50.0 km, while exposing a missing f prefix on the Closest overall approach: print statement.

Security Engineering Relevance
In security and infrastructure engineering, protecting critical systems depends on schema validation, telemetry sanity checks, visibility, and early anomaly detection. Validating trajectory schemas and finite position/velocity vectors before computing physical bounds (altitude and orbital speed), applying ECI-to-ECEF coordinate rotations, rendering 2D/3D orbits, or flagging close approaches mirrors defensive engineering practices: catching malformed or anomalous data early, maintaining auditable checks, and reducing blind spots around high-value orbital assets.
