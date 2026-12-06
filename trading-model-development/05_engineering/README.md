# Engineering

Keep research logic separate from execution and portfolio simulation.

Suggested structure:
- `architecture/` — design decisions and interfaces
- `src/` — reusable Python package
- `backtest_engine/` — simulation and portfolio logic
- `tests/` — unit, integration, and regression tests

Pin dependencies in a lockfile or requirements file once versions are verified. Never commit secrets.
