# Shared Resources

This directory contains shared schemas, contracts, and constants used across all modules.

## Structure

```
shared/
├── schemas/       # JSON Schema definitions for inter-module data
├── contracts/     # Interface contracts between modules
└── constants/     # Shared constants, enums, and configuration values
```

## Important

> ⚠️ **Do not modify files in this directory without team approval.**
>
> Changes to shared schemas and contracts affect all modules. Any modification must be discussed with the team leader and all affected module owners before merging.

## Data Flow

The schemas define the data pipeline:

```
scan-request  →  extraction-result  →  compliance-result  →  report
```

Each module consumes the output of the previous module using these standardized schemas.
