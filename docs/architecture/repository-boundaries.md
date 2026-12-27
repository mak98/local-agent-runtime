# Repository boundaries

## Purpose

This repository contains the headless Local Agent Runtime. Its code and public
contracts should be understandable and usable without bundling a particular UI
or a catalog of agent definitions.

## Responsibilities

The runtime repository is responsible for:

- Runtime execution and run lifecycle.
- Runtime-enforced policy for model and tool interactions.
- Runtime observability and operational interfaces.
- Documenting and maintaining the contracts exposed to clients and agent
  definitions.

The exact allocation of these responsibilities to modules or packages is not
yet decided.

## Outside this repository

- **User interface:** a separate client that communicates with the runtime
  through its documented interface.
- **Agent definitions:** separate content describing agents and their intended
  work. Definitions may request capabilities, but the runtime decides whether
  those capabilities are permitted.

These are logical boundaries. They do not require that every component run as a
separate process.

## Cross-boundary changes

Changes to a runtime interface should be documented, reviewed for compatibility,
and versioned according to a policy established before external clients depend
on it. Work spanning repositories should have linked issues so that each
repository has a clear, independently reviewable deliverable.
