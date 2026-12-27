# Vision and scope

## Vision

Build a local-first runtime that provides the execution backbone for running
agentic automations on a user's Mac. It should support concurrent agent runs
while making their lifecycle, permissions, tool activity, and outcomes
understandable and governable.

This is both a personal learning project and a foundation for local generative
AI workflows. The architecture should grow from working examples rather than
assuming a complete platform design up front.

## Goals

- Run and coordinate multiple agent executions on a local machine.
- Keep model inference local by default, using locally hosted models or a
  user-controlled local server.
- Make tool use explicit and governable, with policies enforced by the runtime
  rather than trusted solely to agents.
- Provide useful observability into execution, decisions, and failures.
- Keep the runtime usable independently of any user interface or particular
  collection of agents.
- Document decisions and evolving system context in the repository.

## Scope

This repository owns the headless runtime and the interfaces needed to integrate
it with other components. The exact runtime responsibilities and interfaces will
be refined as implementation begins.

At a high level, the runtime is expected to be responsible for:

- Managing agent run lifecycle and concurrency.
- Coordinating model and tool interactions.
- Applying runtime-level policies and recording relevant activity.
- Exposing a stable interface for clients and agent definitions.

These are project boundaries, not a finalized component design.

## Non-goals for this repository

- Building the user interface.
- Maintaining a catalog of agent definitions or user-facing agent recipes.
- Requiring a cloud service for runtime operation or model inference.
- Committing in advance to specific frameworks, databases, model providers,
  tool protocols, or data-ingestion and retrieval designs.

## Local-first and network access

The default design target is local operation and local model inference. Some
optional integrations may need network access or interact with external
services. Such access must be an explicit capability, not an implicit
consequence of configuring an agent. The exact configuration and policy model
is an open design question.

## Success criteria

The project should make it possible to execute useful agentic workflows locally
while answering, from recorded runtime context, what ran, which capabilities it
used, and how it completed or failed. Specific performance, scale, and
reliability targets will be established when representative workloads exist.
