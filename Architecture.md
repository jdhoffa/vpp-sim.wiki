# Architecture

## Overview

`vpp-sim` is a timestep simulation engine with modular device models, controller logic, scenario configuration, and optional telemetry/API surfaces.

High-level flow per run:

1. Load preset or TOML scenario
2. Initialize simulation state and devices
3. Iterate timesteps
4. Compute control/dispatch and enforce constraints
5. Record telemetry and print summaries
6. Emit end-of-run KPIs

## Core Code Areas

- `src/main.rs`: Program entrypoint and high-level wiring
- `src/cli.rs`: CLI argument parsing and run options
- `src/scenario.rs`: Scenario schema/loading/validation
- `src/runner.rs`: Simulation lifecycle orchestration
- `src/sim/`: Simulation engine and control surfaces
- `src/devices/`: Device models (solar, battery, EV charger, baseload)
- `src/telemetry.rs`: Per-step telemetry schema/collection
- `src/reporting.rs`: KPI calculations/report output
- `src/api.rs`: HTTP endpoints for state and telemetry snapshots

## Simulation Pipeline

At each timestep, the engine typically performs:

1. Resolve current exogenous conditions and demands
2. Apply aggregator/controller decisions
3. Enforce feeder/device constraints
4. Compute tracking error and DR achievement
5. Persist telemetry row and update latest state

## Design Intent

- Deterministic behavior for fixed scenario + seed
- Clear separation between model inputs (scenario), runtime logic (sim/controller), and outputs (telemetry/reporting)
- CLI-first operation with optional HTTP introspection

