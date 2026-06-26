# Constants & Magic Values Rules

## Goal

Important repeated values should have one clear source of truth.

Small local literals are allowed when they are obvious and not shared business rules.

## Values to Centralize

Consider centralizing repeated:

- business status strings
- event names
- cache keys
- storage keys
- route names or route paths
- API paths
- regular expressions
- default values
- pagination sizes
- timing intervals
- feature flags

## When Local Values Are Fine

Local literals are fine when:

- they are used once
- they are purely presentational
- they do not encode a business rule
- extracting them would reduce readability
- the value is tightly coupled to a local implementation detail

## Runtime and Type Consistency

When a value is needed at runtime and in types, prefer deriving the type from the runtime value when practical.

Avoid maintaining the same value set twice by hand.

## What Not to Do

Do not:

- scatter business status strings across conditions
- maintain duplicate constants in multiple modules
- create global constants for every small local literal
- separate runtime constants and type unions when they must stay identical
