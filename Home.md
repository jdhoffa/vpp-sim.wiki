Welcome to the `vpp-sim` wiki.

This project simulates a small C&I site-scale Virtual Power Plant (VPP) in fast-forwarded, discrete timesteps. It models DER dispatch, flexible demand, feeder constraints, and demand response events under an aggregator control loop.

## Start Here

- [Glossary](https://github.com/jdhoffa/vpp-sim/wiki/Glossary)
- [Architecture](https://github.com/jdhoffa/vpp-sim/wiki/Architecture)
- [Scenario Format (TOML)](https://github.com/jdhoffa/vpp-sim/wiki/Scenario-Format-(TOML))
- [Controller Behavior](https://github.com/jdhoffa/vpp-sim/wiki/Controller-Behaviour)
- [Telemetry & KPIs](https://github.com/jdhoffa/vpp-sim/wiki/Telemetry-&-KPIs)
- [HTTP API](./HTTP-API.md)
- [Contributing & Development](https://github.com/jdhoffa/vpp-sim/wiki/Contributing-&-Development)

## Project Scope

`vpp-sim` currently focuses on:

- On-site solar PV
- Battery dispatch with SoC tracking
- Flexible demand (for example EV charging profiles)
- Inflexible baseline demand
- DR event windows and curtailment
- Feeder import/export limits
- Timestep telemetry and end-of-run KPI summaries

## Quick Run

```bash
cargo run --release -- --preset demo
```

Run with CSV telemetry:

```bash
cargo run --release -- --preset demo --telemetry-out telemetry.csv
```

Run with API enabled:

```bash
cargo run --release -- --preset demo --api-bind 127.0.0.1:8080
```

