# ADR-0001: Use this repository as the managed AI project template

## Status

proposed

## Context

This repository currently contains the AI working agreements and Architect-Led AI Delivery guidance, but no application implementation. The team needs a reusable starting point for Business Central and Azure projects that keeps a human Architect responsible for architecture decisions and prevents AI developers from implementing work that conflicts with the approved architecture.

The Architect needs both a guided process for creating a new project's architecture and a concise readiness checklist for experienced Architects. Feature requests and support issues also need an architecture conflict check before code changes.

## Decision

Use this repository as the managed GitHub template for Business Central and Azure projects, rather than creating a separate template repository.

The template will provide:

- Canonical AI working agreements and tool-specific entry points.
- A guided Architect process and an experienced-Architect readiness checklist based on the same required deliverables.
- Starter formats for architecture documentation and ADRs.
- A developer preflight that reports a blocking error when required architecture deliverables are missing, unaccepted, conflicting, or uncertain.

Project-specific TOGAF documentation and ADRs will be created and maintained in each project repository. Only the human Architect may accept an ADR. The template's exact pre-edit hook and CI integrations require validation for the supported AI tools and are not established by this ADR.

## Considered options

1. Keep this repository as the InfoScreens application repository and create a separate managed template repository.
2. Use this repository as the managed template because it currently has no application implementation and already contains the relevant governance guidance.

Option 2 is proposed because it avoids maintaining a second source of reusable rules. If this repository later acquires project-specific application code, reassess whether to split the template from the application.

## Consequences

- The repository name, README, and starter materials should describe a reusable template rather than the InfoScreens application.
- New projects will be created from this template and will own their project-specific architecture documents.
- Template changes will not automatically update repositories already created from it; a separate update and versioning approach must be agreed.
- The required architecture deliverables and the technical enforcement mechanism must be defined before the readiness gate is implemented.
