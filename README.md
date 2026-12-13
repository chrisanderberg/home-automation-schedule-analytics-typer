# Reporting CLI

This repo is one half of the current split architecture for home automation
schedule analytics.

It exists to do interpretive analytics and report generation:
- fetch aggregated CSV data from the aggregation service
- run KDE smoothing
- run CTMC inference
- generate plots, tables, and reports

It is intentionally a CLI workflow rather than a browser UI or long-running
service.

## What problem this version solves

The project is meant to infer what users actually prefer in automated home
environments, not merely summarize what an automation rule happened to do.

The key interpretation is:
- holding time mostly reflects model behavior
- user-initiated transitions are corrective preference signals
- KDE is used to stabilize sparse weekly bucket data
- CTMC stationary distributions are used as the preference estimate

## Why this repo exists separately

The aggregation side is deterministic and storage-focused:
- ingest events
- bucket them across all clocks
- store quarter-partitioned aggregate data
- export merged CSV data

The reporting side is interpretive and analysis-focused:
- fetch CSV data
- run KDE smoothing
- run CTMC inference
- generate plots, tables, and reports

This separation exists so reporting needs do not distort the service design,
and so the service does not grow UI or report-generation concerns that belong
in Python analytics tooling.

## What is canonical

- The aggregation service is the sole writer of the canonical SQLite database.
- This CLI is read-only.
- The HTTP + CSV interface is the contract between the two repos.

## Core invariants

- The system always computes all five clocks in parallel:
  - `utc`
  - `local`
  - `mean_solar`
  - `apparent_solar`
  - `unequal_hours`
- Time-of-week is bucketed into 5-minute buckets.
- There are 2016 buckets per week per clock.
- Quarter boundaries are UTC calendar quarters.
- Aggregates are stored internally by quarter and exported by merging the
  selected quarters together.
- Holding values are elapsed milliseconds.
- Transition values are counts.
- Only user-initiated transitions are recorded as transitions.

## API and timestamp contract

The aggregation service exposes:
- `POST /holding-intervals/{controlId}/{modelId}`
- `POST /transitions/{controlId}/{modelId}`
- `GET /data/{controlId}/{modelId}/data.csv`

Timestamp inputs use ISO 8601 strings with:
- millisecond precision
- an explicit timezone offset or `Z`

The service does not accept epoch-millisecond timestamps in the API.

## CSV contract

The CSV export returns one row per `(clock, tow_bucket)` after summing the
selected quarters together.

The columns are:
- `clock`
- `tow_bucket`
- `state_0_holding_ms` through `state_{N-1}_holding_ms`
- `transition_i_to_j_count` for all `i != j`

`tow_bucket` is part of the contract and uses values like:
- `Mon 00:00-00:05`
- `Wed 13:50-13:55`

## What is intentionally not part of this version

This CLI should not:
- write to the aggregation database
- bypass the API contract
- redefine aggregation semantics
- require a browser UI

## Implementation warning

The CLI should treat the aggregation service and its CSV export as the
canonical source of truth. It should not quietly invent alternate aggregation
rules or alternate data contracts.

## Spec files

- `shared-contract-spec.md`
- `reporting-cli-spec.md`
