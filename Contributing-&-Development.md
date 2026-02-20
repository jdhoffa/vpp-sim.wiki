## Local Setup

Prerequisites:

- Rust (stable)
- Cargo

## Common Commands

Format:

```bash
cargo fmt
```

Build:

```bash
cargo build
```

Test:

```bash
cargo test
```

## Repository Layout

- `src/`: Core simulator code
- `src/devices/`: Device models
- `src/sim/`: Simulation logic
- `tests/`: Integration and benchmark-style tests
- `scenarios/`: Built-in TOML scenarios
- `.github/workflows/`: CI workflows
- `README.md`, `CONTRIBUTING.md`: Project docs and contribution guidance

## Development Guidelines

- Keep PRs scoped to a clear behavioral change.
- Update tests/docs when behavior changes.
- Prefer small, explicit diffs over broad refactors.
- Preserve deterministic behavior for fixed scenario + seed whenever possible.

## Suggested Change Checklist

1. Implement focused change.
2. Run `cargo fmt`.
3. Run `cargo test`.
4. Validate with at least one scenario run.
5. Confirm telemetry/KPI changes are understood and intentional.

## Useful Run Patterns

Preset demo:

```bash
cargo run --release -- --preset demo
```

Specific scenario:

```bash
cargo run --release -- --scenario scenarios/dr_event.toml
```

With telemetry output:

```bash
cargo run --release -- --scenario scenarios/high_solar.toml --telemetry-out telemetry.csv
```

