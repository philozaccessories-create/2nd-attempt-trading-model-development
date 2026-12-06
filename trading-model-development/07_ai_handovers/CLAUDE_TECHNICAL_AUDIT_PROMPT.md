# Claude — Initial Technical Audit

You are reviewing an existing quantitative trading research repository. Do not begin by coding.

1. Read `README.md`, the project control files, and the Kimi consolidated research document.
2. Inventory the available specifications and source references.
3. Audit each model for ambiguous or contradictory rules.
4. Check formulas and operational definitions for determinism and look-ahead risk.
5. Verify that proposed parameters are not misrepresented as established.
6. Identify missing data, timezone, session, calendar, spread, commission, swap, and slippage assumptions.
7. Review the proposed Python/pandas/vectorbt stack for version compatibility before pinning dependencies.
8. Produce `CLAUDE_AUDIT_REPORT.md` with severity-ranked findings, evidence, and recommended resolutions.
9. Produce a P0 dependency checklist and a revised implementation plan.

Do not claim a model is profitable or validated without reproducible test evidence. Do not silently change accepted decisions. Label all new proposals explicitly.
