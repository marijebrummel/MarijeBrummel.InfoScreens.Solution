# AGENTS.en.md - Working agreements for AI agents

This is the English translation of the canonical [`AGENTS.md`](AGENTS.md). If they differ, follow `AGENTS.md`.
These instructions apply to all AI agents (GitHub Copilot, Claude Code, others) and to people working on this Business Central/Azure project.

Before starting work, read:

- [`docs/ai/BasicRules.md`](docs/ai/BasicRules.md)
- [`docs/ai/Architect-Led-AI-Delivery.md`](docs/ai/Architect-Led-AI-Delivery.md)
- Relevant ADRs in `docs/adr/`, if present.

## 1. Sources of truth

For architecture decisions, use this precedence:

1. `docs/adr/` - ADRs with status `accepted`; these are binding.
2. `docs/togaf/` - TOGAF phase files; rationale and context.
3. `docs/diagrams/` - Mermaid diagrams; illustrative and non-binding.
4. Code and other documentation.

The higher source always wins. A diagram or outdated text never overrides an accepted ADR. This file describes the working process; it does not introduce architecture decisions.

## 2. Roles and decision-making

- **Architect**: a human who maintains architecture documentation and reviews ADRs. Only the architect accepts ADRs.
- **Developer**: a human who builds with a coding agent within accepted ADRs.
- Agents are tools. Humans make and confirm decisions.

## 3. Rules for all agents

1. Before each change, read relevant ADRs in `docs/adr/`, if present.
2. Never deviate from an ADR with status `accepted`.
3. Stop if a request conflicts with an accepted ADR. Explain the conflict and request architect review; do not silently change code or an existing ADR.
4. If work requires an architecture decision for which no applicable accepted ADR exists, stop implementation and propose a new ADR with status `proposed`. Resume architecture-dependent implementation only after the architect accepts it.
5. Never set an ADR to `accepted` yourself. Only the human architect may do so.
6. Do not invent architecture decisions, components or integrations that are not in the documentation. Ask when unclear.
7. Work that requires no new architecture decision may proceed when it stays within existing accepted decisions.
8. Keep changes small and within the requested scope.

## 4. ADR conventions

- One file per decision: `docs/adr/NNNN-short-title.md`.
- Fields: Status (`proposed`/`accepted`/`superseded`), Context, Decision, Considered options, Consequences.
- Keep a superseded ADR with status `superseded by NNNN`; do not delete it.
- Reference the ADR from the relevant TOGAF phase file.

## 5. Diagrams and review

- Mermaid diagrams live in `docs/diagrams/`.
- Update a diagram when an accepted architecture decision affects it.
- Diagrams are illustrative; the ADR applies if they disagree.
- During review, verify that changes match relevant accepted ADRs.
