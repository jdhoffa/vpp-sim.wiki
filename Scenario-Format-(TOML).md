# Scenario Format (TOML)

## Overview

Scenarios define the simulation configuration. `vpp-sim` supports built-in presets and TOML files.

Run a scenario file:

```bash
cargo run --release -- --scenario scenarios/baseline.toml
```

Bare filename resolution from `./scenarios` is supported:

```bash
cargo run --release -- --scenario high_solar.toml
```

## Canonical Keys

- `houses` (`u32`, `> 0`)
- `feeder_kw` (`f32`, `> 0`)
- `seed` (`u64`)
- `steps_per_day` (`usize`, `> 0`)
- `solar_kw_peak_per_house` (`f32`, `>= 0`)
- `dr_start_step` (`usize`, `< steps_per_day`)
- `dr_end_step` (`usize`, `<= steps_per_day` and `> dr_start_step`)
- `dr_reduction_kw_per_house` (`f32`, `>= 0`)

## Example

```toml
houses = 20
feeder_kw = 200.0
seed = 42
steps_per_day = 24
solar_kw_peak_per_house = 5.0
dr_start_step = 17
dr_end_step = 21
dr_reduction_kw_per_house = 1.5
```

## Built-in Scenarios

Located in `scenarios/`:

- `baseline.toml`
- `high_solar.toml`
- `dr_event.toml`

## Practical Notes

- Keep `dr_start_step`/`dr_end_step` aligned with your chosen timestep granularity.
- Use fixed `seed` values when comparing controller changes to keep runs reproducible.
- Use multiple scenario files to isolate one variable change at a time.

