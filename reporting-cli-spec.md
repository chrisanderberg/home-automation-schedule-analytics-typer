# Reporting CLI Spec

## Goal

Build a Typer-based CLI that fetches aggregated CSV data from the aggregation
service and produces useful analysis outputs.

This tool is not a web service and is not a graphical UI. It is a command-line
workflow for fetching data, running math, and generating human-consumable
artifacts.

## Tech stack

- Python
- Typer
- pandas
- matplotlib

Additional scientific libraries may be added if needed for KDE smoothing or
CTMC inference.

## Core responsibility boundary

The CLI is responsible for:
- calling the aggregation API
- loading CSV exports
- running KDE smoothing over cyclic time-of-week buckets to stabilize sparse
  weekly aggregate data
- fitting CTMC-based preference models from holding and transition aggregates to
  infer user preference rather than reporting raw occupancy directly
- computing stationary-distribution-based preference outputs
- generating plots, tables, and reports

The CLI is not responsible for:
- writing to the aggregation database
- redefining aggregation storage semantics
- requiring a browser UI

## Inputs

Minimum required inputs:
- aggregation service base URL
- `controlId`
- `modelId`

Optional inputs:
- `start-quarter`
- `end-quarter`
- output directory
- analysis parameters

## Data contract assumptions

The CLI must treat the aggregation service as the canonical source of truth.

It must assume:
- quarter filtering happens server-side
- the returned CSV is already merged across the requested quarter range
- `tow_bucket` is the authoritative bucket identifier in the CSV
- the number of state holding columns varies with control cardinality
- the number of transition columns varies with control cardinality

## CSV schema

The CLI consumes this schema:
- `clock`
- `tow_bucket`
- `state_0_holding_ms` through `state_{N-1}_holding_ms`
- `transition_i_to_j_count` for all `i != j`

## Analytics intent

The CLI uses the aggregated data for two distinct analytical purposes:

- **KDE smoothing** is used to stabilize sparse cyclic time-of-week data so
  nearby buckets can inform each other instead of producing brittle,
  low-sample-point estimates.
- **CTMC inference** is used to combine holding-time evidence and
  user-initiated transition evidence into a preference model whose stationary
  distribution is treated as the preference estimate for a given clock and
  time-of-week bucket.

The intent is not merely to summarize what the automation model did. The intent
is to infer what the user appears to prefer from corrective behavior over time.

## CLI behavior

The initial CLI should support:
- fetching data from the aggregation service
- loading the returned CSV into analysis structures
- running KDE smoothing and CTMC inference
- generating raw plots and derived outputs

The exact command layout can evolve, but it should stay simple and scriptable.

## Output types

Likely outputs include:
- PNG plots
- SVG plots
- CSV or TSV derived tables
- Markdown reports
- HTML reports

## Test expectations

Required test coverage:
- request construction
- CSV parsing
- analysis steps independent of the service
- report generation from saved CSV fixtures where practical

The CLI should be easy to test against fixture CSV files without requiring a
live service for every test.
