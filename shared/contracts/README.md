# Contracts

This directory defines the interface contracts between modules.

Contracts specify how modules communicate with each other — the expected function signatures, API endpoints, or message formats.

## Purpose

- Ensure modules can be developed independently.
- Provide clear boundaries between module responsibilities.
- Allow modules to be replaced or upgraded without breaking others.

## Guidelines

- All inter-module communication must use contracts defined here.
- Do not modify contracts without team approval.
- When adding a new contract, document the producing and consuming modules.

## Status

🚧 Contracts will be defined as modules begin implementation.
