# Architecture overview

## Status

This is a conceptual overview, not a committed component diagram or technology
selection. It captures the intended boundary of the runtime and highlights
questions that implementation work must resolve.

## System context

The runtime is a local service/process that accepts requests to execute agent
work and coordinates that work on the host machine.

```text
Client (for example, a separate UI)
                 |
                 | versioned runtime interface (to be designed)
                 v
      Local Agent Runtime
       |        |        |
     models   tools   run records
   local-first  governed  local-first
```

Agent definitions are maintained outside this repository. They describe work
for the runtime to execute, but the runtime must validate requests and enforce
its own policies; an agent definition is not itself an authorization grant.

## Responsibilities to design

The runtime architecture will need to address:

- **Run lifecycle:** accepting work, tracking state, cancellation, failures, and
  completion.
- **Concurrency and resources:** coordinating concurrent runs within
  user-configurable and machine-appropriate limits.
- **Model access:** a replaceable boundary for local inference backends.
- **Tool access:** a governed boundary for built-in tools and, if selected,
  external tool protocols such as MCP.
- **Policy:** explicit permissions and approval behavior enforced at the
  execution boundary.
- **Observability:** useful run events and diagnostic context, with deliberate
  handling of sensitive prompts, outputs, and local data.
- **Client interface:** a stable, versioned contract that does not require a
  specific UI implementation.

These are design concerns, not a promise that each becomes a separate service
or package.

## Data and retrieval

Local files, databases, remote data sources, indexing, and retrieval have not
been assigned to specific components. The runtime must ultimately participate
in enforcing access policies for agent work, but the location and extent of
connector and retrieval implementations remain open.

## Trust and privacy principles

- Prefer local execution and local model inference.
- Make network access and external integrations explicit.
- Treat agent-provided instructions and tool output as untrusted input.
- Enforce authorization in the runtime, not only in prompts or UI controls.
- Make consequential tool actions subject to an explicit policy.
- Minimize and govern retention of sensitive execution content.

Concrete threat boundaries, isolation guarantees, and retention defaults need
to be decided before implementing sensitive capabilities.

## Open questions

- What process and API shape best support a local runtime and separate clients?
- How should agent requests and runtime capabilities be represented and
  versioned?
- Which model and tool interfaces should be supported first?
- What persistence and event-retention guarantees are needed?
- What isolation is required for tools that execute code or access files?
- Should the runtime own data connectors and retrieval, or only their policy
  boundary?
- What concurrency limits and resource signals are practical on target Macs?

Resolve these through small implementation stories and Architecture Decision
Records (ADRs), rather than making speculative choices here.
