# ADR-0001: Establish project principles and repository scope

- **Status:** Accepted
- **Date:** 2026-12-26

## Context

The project is starting as a personal effort to learn agent development and
build local generative AI automations. It needs a clear initial boundary and
privacy direction without prematurely selecting an implementation architecture.

## Decision

- Develop this repository as the headless local agent runtime and execution
  backbone.
- Keep the user interface and agent definitions outside this repository.
- Prefer local operation and local model inference.
- Make external integrations and network access explicit and governed.
- Defer detailed technology and component decisions until they are needed by
  implementation, documenting significant choices as ADRs.

## Consequences

- The runtime must define interfaces that can be consumed independently of a
  particular UI or agent catalog.
- Runtime policy cannot rely solely on agent definitions or client-side checks.
- Some integrations may involve external services; these must not be presented
  as offline or local-only.
- Early architecture documentation intentionally leaves implementation
  questions open.

## Alternatives considered

- Design a complete multi-repository platform before runtime implementation.
  This was deferred to avoid speculative commitments.
- Make cloud-hosted model providers part of the default runtime path. This was
  rejected because local-first operation is a foundational project goal.
