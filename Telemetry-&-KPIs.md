# Telemetry & KPIs

## Overview

`vpp-sim` emits per-timestep telemetry and end-of-run KPIs for performance assessment and regression checks.

## CSV Telemetry

Enable CSV export:

```bash
cargo run --release -- --preset demo --telemetry-out telemetry.csv
```

Current schema v1 columns:

- `timestep`
- `time_hr`
- `target_kw`
- `feeder_kw`
- `tracking_error_kw`
- `baseload_kw`
- `solar_kw`
- `ev_requested_kw`
- `ev_dispatched_kw`
- `battery_kw`
- `battery_soc`
- `dr_requested_kw`
- `dr_achieved_kw`
- `limit_ok`

## API Telemetry

Telemetry schema aligns with API schema v1. See [HTTP API](./HTTP-API.md).

## KPI Report

Typical end-of-run KPIs:

- RMSE tracking error
- Curtailment achieved
- Feeder peak load

## Interpretation Tips

- Lower tracking RMSE generally indicates tighter control performance.
- Compare `dr_requested_kw` vs `dr_achieved_kw` for DR efficacy.
- `limit_ok=false` indicates feeder constraint violations that should be treated as high-priority issues.
- Evaluate SoC trends to detect battery saturation or depletion effects.

## Regression Usage

For controller changes:

1. Run fixed-seed scenarios before/after changes.
2. Diff KPI values and inspect key telemetry windows.
3. Confirm no unexpected `limit_ok=false` or DR underdelivery regressions.

