# Architecture

High-level architecture for this work object — orientation, not detailed
implementation design. State the overall solution shape at the altitude of module
boundaries, data flow, and call relationships. This is the work object's accepted
architecture: it is authored during spec, presence-checked at accept, and every
task's execution aligns to it. Leave exact files, interfaces, flags, and
implementation sequence to each task's execution-stage design.

Length scales with the work: fuller for a change that moves boundaries or adds
flows, brief for a small one. A work with no architecture impact may replace the
sections below with a single line:

`No architecture change; touches: <modules>`

## Module Boundaries

Name the modules or components this work touches and what each owns. State any
boundary that moves, any new module, and what stays out of each module's
responsibility. Keep it to the "what owns what," not the "how."

## Data Flow

Describe how data moves through the affected modules for this work: the inputs,
the significant transformations or state changes, and the outputs. Note any new
or changed flow and where it crosses a module boundary.

## Call Relationships

Describe which modules call or depend on which, at module altitude — the shape of
the call graph the work relies on or changes. Name the significant entry points
and dependency directions; do not descend to function signatures or line-level
detail.
