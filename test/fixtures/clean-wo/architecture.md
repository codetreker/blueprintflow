# Architecture

## Module Boundaries

Fixture work object for tests. Touches the harness work-object loader and
validator only; no product module boundary moves.

## Data Flow

A fixture `bf.md` + task specs flow through `loadWo` into `validateWo` for lint
and accept assertions.

## Call Relationships

`cmd-lint` / `cmd-accept` → `loadWo` → `validateWo`. No other call paths.
