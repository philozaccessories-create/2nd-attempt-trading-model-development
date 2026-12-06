# Project Overview

## Purpose
Develop research-backed, technically reproducible, empirically testable trading models.

## Working principles
- Research evidence must be traceable to sources.
- Strategy concepts must be converted into unambiguous, testable rules.
- Models must be implemented independently before any combination is considered.
- Historical performance is not proof of future profitability.
- No model is considered validated without reproducible testing.

## Initial scope to verify
- Markets: EURUSD and US100.
- Timezone convention: New York time.
- Candidate timeframe hierarchies:
  - M > D > H
  - W > 4H > 15m
  - D > H > 5m
  - 4H > 15m > 1m

Confirm the meaning of `M` and `H`, and the intended use of each hierarchy, in the decision register before coding.

## Roles
- Kimi: research extraction and consolidation.
- Claude: technical audit, architecture, implementation, and testing.
- ChatGPT: coordination, independent review, and reconciliation.
- GitHub: versioned project source of truth.
