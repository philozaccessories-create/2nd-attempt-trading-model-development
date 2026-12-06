# Trading Model Development

Central repository for research, specifications, engineering, data governance, and validation of quantitative trading models.

## Project workflow

1. **Research (Kimi):** collect, extract, classify, and consolidate source material.
2. **Repository (GitHub):** maintain the versioned source of truth.
3. **Engineering (Claude):** audit specifications, implement models, and build tests.
4. **Review (ChatGPT):** coordinate work, challenge assumptions, and review outputs.
5. **Validation:** reproduce results, test robustness, and conduct out-of-sample and forward testing.

## Current project scope

- Initial markets: EURUSD and US100 (subject to verification against the project decision register).
- Reported technical stack: Python, pandas, and vectorbt (versions and compatibility must be verified before implementation).
- Candidate models:
  - S1 — Williams Structure EA
  - S2 — Liquidity Sweep Reversal
  - S3 — MMXM 2nd-Leg
  - S4 — FVG Retest

These are research candidates, not proven profitable strategies.

## Where to put Kimi's document

Save the original Kimi Markdown deliverable in:

`02_extracted_knowledge/technical_research_repository_v1.0.md`

Keep the original unchanged. Add later corrections as new versions or separate review documents; do not silently overwrite source material.

## Repository rules

- Preserve source references and provenance.
- Distinguish FACT, FINDING, THEORY, HYPOTHESIS, CLAIM, and GAP.
- Mark proposed parameters as proposed; never present them as established.
- Do not record backtest results unless they are reproducible and their data, assumptions, and code version are recorded.
- Keep raw market data out of Git unless it is small, redistributable, and explicitly approved.
- Never commit API keys, passwords, account credentials, or private tokens.
- Use descriptive filenames and commit messages.
- Update `00_project_control/CHANGELOG.md` when meaningful project decisions or milestones change.

## Suggested first steps

1. Add Kimi's Markdown document to `02_extracted_knowledge/`.
2. Add original source documents to `01_research_library/` or link to their controlled external storage.
3. Ask Claude to audit the repository before implementation.
4. Resolve the P0 gaps and document the decisions.
5. Implement and validate one model at a time, beginning with S1 if its specification survives audit.
