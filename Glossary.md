## Virtual Power Plant (VPP)

A software-coordinated portfolio of distributed assets that can respond as a single controllable resource.

In `vpp-sim`, the VPP role is represented by the aggregator/controller logic that dispatches available flexibility while honoring constraints.

## Distributed Energy Resources (DERs)

Small, grid-connected energy assets located near demand. In this simulator, DER-like assets include:

- Solar PV
- Battery storage
- Flexible electric demand assets (for example EV charging)

## Aggregator

The control layer that coordinates device behavior at each timestep to track targets and satisfy operating constraints.

## Flexible Load

Demand that can be shifted, curtailed, or otherwise controlled within limits. Example: EV charging demand.

## Inflexible Load (Baseline Load)

Demand that must be served as-is and is not generally dispatchable. In outputs, this appears as baseline load values.

## Demand Response (DR)

A time-bounded curtailment request where the system attempts to reduce demand by a configured amount.

## Feeder

The site interconnection point where import/export limits are enforced.

## Feeder Limit

Configured power boundary on feeder import/export. A timestep is compliant when `LimitOK=true`.

## Timestep

One discrete simulation interval (for example 5-minute or 1-hour, depending on scenario settings).

## Dispatch

The control decision for how much each controllable asset should produce/consume at a timestep.

## State of Charge (SoC)

Battery energy state, reported as a percentage.

## Telemetry

Per-timestep structured data emitted by the simulator (console, CSV, API).

## KPI

End-of-run aggregate metric used to assess controller performance (for example RMSE tracking error, curtailment achieved, feeder peak).

