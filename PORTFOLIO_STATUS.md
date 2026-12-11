# Portfolio Status

Generated: 2026-12-11T10:12:58.745206+00:00

Projects: **6** · Enabled: **2** · Dispatch-eligible now: **0** · Needs human: **3**

| Project | Lifecycle | Experiment | Worker | Monitor | Human |
| --- | --- | --- | --- | --- | --- |
| crypto_funding_basis | CLOSED | E002 / Finite feasibility sequence ended without valid checkpoint evidence / STOPPED | disabled | — | no |
| kalshi_market_maker | NEEDS_HUMAN | E001 / V2 one-time verification skipped outside approved launch window; E001 not started / PREREGISTERED | not configured | — | YES |
| crypto_trading_bot | STOPPED | EXP-010 / EXP-010 terminal observation-gap stop; independent paper study incomplete / STOPPED | disabled | WARNING | YES |
| alpaca_paper_trading_bot | BLOCKED | E001 / Paper execution validation and historical-fidelity audit / BLOCKED | not configured | ERROR | YES |
| systematic_futures | CLOSED | E003 / TRAIN / STOPPED | disabled | — | no |
| prediction_market_arbitrage | CLOSED | E003 / Payoff-invariant proof gate / STOPPED | disabled | — | no |

## crypto_funding_basis

- Repository: williammolina489/crypto-funding-basis-bot
- Enabled: false
- Lifecycle: CLOSED
- Decision hint: STOP
- Dispatch eligible: false
- Current blockers:
  - Checkpoint A was launched by GitHub Actions after the frozen 2026-09-23 10:00–12:00 America/New_York authorization window had already closed, so the validator failed before any production network request.
  - The preregistered technical retry was allowed only inside the same frozen checkpoint window. That window has expired, so no E002 retry remains authorized.
  - Because Checkpoint A never produced valid E002 evidence, Checkpoints B and C correctly did not advance the experiment.
- Next permitted actions:
  - Preserve all E001/E002 evidence and frozen research files; do not schedule or authorize any more jobs in this project.

## kalshi_market_maker

- Repository: williammolina489/kalshi-market-maker-research
- Enabled: true
- Lifecycle: NEEDS_HUMAN
- Decision hint: NEEDS_HUMAN
- Dispatch eligible: false
- Last result: kalshi-e001-24h-integrity-smoke
- Human action required: **YES** — The one-time October 14 V2 launch authorization expired unused. No retry or official E001 launch is currently authorized.
- Current blockers:
  - Original 24h infrastructure smoke retained 10,698 genuine cadence-gap records and is REVIEW_REQUIRED; do not change original evidence or infer 99.5% coverage.
  - Scheduled run 38657771435 began at 2026-10-15 00:03 UTC outside the 2026-10-14 21:25–22:25 UTC gate; launch job safely skipped and all five collection jobs and integrity review were skipped.
  - Any official E001 30-day economic evidence, promotion decision or live trading still needs separate explicit authorization. V2 integrity review must inspect real raw slots, complete replay, not economics.
- Next permitted actions:
  - Preserve original and V2 skip evidence; review infrastructure scheduling reliability without opening economic data.
  - Any new read-only verification requires a new explicit owner authorization and verified no-cost capacity; official E001 remains stopped pending separate approval.

## crypto_trading_bot

- Repository: williammolina489/crypto-trading-bot
- Enabled: false
- Lifecycle: STOPPED
- Decision hint: STOP
- Dispatch eligible: false
- Operational monitor: WARNING (checked 2026-12-03T18:08:34.336165+00:00)
- Human action required: **YES** — EXP-010 is terminal under its frozen protocol. Any new study requires separate explicit authorization after scheduler reliability review.
- Current blockers:
  - 2026-11-13 run 43498360820 latched OBSERVATION_GAP; durable report records STOPPED, zero completed study cycles and one paper round trip. Scheduled collection was disabled by the terminal workflow step.
  - Frozen eight-hour observation-gap rule prohibits automatic recovery or continuation of this run.
- Next permitted actions:
  - Preserve exp010-evidence branch and all original ledger events; diagnose missed scheduler observations without altering the study.
  - Require a separate explicit owner decision before proposing any new prospective study; do not restart EXP-010 or retired strategies.

## alpaca_paper_trading_bot

- Repository: williammolina489/alpaca-paper-trading-bot
- Enabled: true
- Lifecycle: BLOCKED
- Decision hint: NEEDS_HUMAN
- Dispatch eligible: false
- Operational monitor: ERROR (checked 2026-12-11T10:12:57.691759+00:00)
- Human action required: **YES** — Existing Alpaca paper bot reports reconciliation halted with entries disabled and not-flat status. Separate review is required before resuming entries; consolidation did not modify or clear the halt.
- Current blockers:
  - Historical validation remains incomplete for scan opportunity sampling, point-in-time screener seeds, partial-fill realism, and protective-order/fill fidelity.
  - 2026-11-13 read-only /health: paper=true, process/database OK, entries_disabled=true, reconciliation_status=halted, flatten_status=not_flat. Preserve this existing halt; do not force resume or flatten.
  - 2026-12-03 orchestrator monitor confirmed fresh heartbeat, process/database OK, paper=true, entries_disabled=true, reconciliation halted and not_flat. Exact broker/local mismatch and current equity are not available from sanitized health.
- Next permitted actions:
  - Continue read-only health monitoring and preserve paper broker/database state.
  - Diagnose the existing reconciliation halt before any separate decision to resume paper entries; keep strategy/risk configuration frozen.
  - Obtain authenticated read-only status, positions, orders, trades and exact halt reason; compare broker and local state before proposing a repair. Do not resume or flatten on health status alone.

## systematic_futures

- Repository: williammolina489/systematic-futures-bot
- Enabled: false
- Lifecycle: CLOSED
- Decision hint: STOP
- Dispatch eligible: false

## prediction_market_arbitrage

- Repository: williammolina489/prediction-market-arbitrage-scanner
- Enabled: false
- Lifecycle: CLOSED
- Decision hint: STOP
- Dispatch eligible: false

## Safety posture

This page is generated from machine-readable GitHub state. It does not authorize live trading, spending, methodology changes, protected-data access, or default-branch merges.
