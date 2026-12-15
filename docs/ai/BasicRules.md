# Human-Architect-in-the-Loop: Governing AI Coding Agents on Business Central and Azure

## Summary

This document describes a working model for AI-assisted delivery of Business Central / Azure solutions. A human architect owns the design (TOGAF and ADRs). AI coding agents build only within that design. Feature requests and support tickets that conflict with the architecture are not silently implemented or auto-resolved: the requester must first return to the room with the architect.

## Claim

The individual building blocks are established. The contribution is the combination:

1. A **human architect** who works outside the coding agent, using TOGAF for the design and ADRs for decisions.
2. A **"back into the room" rule**: any feature request (Product Owner) or support ticket (support engineer/customer) that conflicts with accepted architecture is stopped until the requester has resolved it with the architect.
3. Application to **Business Central with an Azure component**.

We do not claim to have invented role-based agents, GitHub Issues as a work queue, or ADRs.

## Model

### Roles

| Role | Actor | Responsibility |
|---|---|---|
| Architect | Human (assisted by Copilot in VS Code) | TOGAF phase files, ADRs, diagrams, stakeholder deck. Only role that can accept ADRs. |
| Product Owner | Agent (or human) | Feature requests as GitHub Issues. |
| Support engineer / customer | Agent (or human) | Support tickets as GitHub Issues. |
| Developer | Human with a coding agent (e.g. Claude Code) | Builds within accepted ADRs. |

### Sources of truth (highest wins)

1. `docs/adr/` - ADRs with status `accepted` (binding)
2. `docs/togaf/` - TOGAF ADM phase files (rationale)
3. `docs/diagrams/` - Mermaid diagrams (illustrative)
4. Code and other documentation

### Flow

1. **Design phase.** The architect works through the TOGAF phases, records each decision as an ADR (`proposed`), defends it, and accepts it.
2. **Handover.** Architecture-dependent development starts only when the relevant ADRs are `accepted`. Work that needs no new architecture decision may proceed within the accepted architecture. `AGENTS.md` tells every agent what is binding.
3. **Intake via GitHub Issues.** Work also starts from a feature request or support ticket.
4. **Conflict check.** Each issue is checked against accepted ADRs.
   - No conflict: proceed to implementation.
   - Conflict: stop. The requester returns to the room with the architect. The outcome is either a changed request or a new/superseding ADR.
5. **Implementation and review.** The developer builds; PR review checks conformance to the ADRs.
6. **Governance.** Deviations never happen silently. They go through a new ADR that the architect approves.

### Guardrails for agents

- Read the relevant ADRs before any change.
- Never deviate from an `accepted` ADR.
- On conflict: stop, explain, and propose a new ADR (`proposed`).
- Never set an ADR to `accepted`.
- Do not invent components, integrations or decisions.

## Why a human architect

Agents follow documentation with confidence, including documentation that is outdated or wrong. A named human owner for the design and for changes keeps the repository from developing a second, drifting source of truth. The "back into the room" rule keeps accountability for architectural trade-offs with people.

## Related work

Role-based agent teams with GitHub Issues and ADRs already exist. In most of them, the architect is itself an agent.

- [agent-squad-hq](https://github.com/bera-software/agent-squad-hq): issue → Product Owner → Architect (design PR + ADR for large or architectural work) → Engineer → Reviewer, with human approval at chosen gates; agents cannot merge or deploy.
- [Open Software Factory](https://github.com/achisolomon/open-software-factory): Claude Code plugin with PM, architect, developer, QA and other agents behind review and approval gates.
- [agent-squad (SQUAD.md)](https://github.com/gzurl/agent-squad/blob/main/SQUAD.md): a CTO/architect role that must agree significant decisions with the human CEO. This is the closest to a human-in-the-loop architecture decision.
- Orchestrator-style pipelines (PM → Architect → Developer → Reviewer) in open repositories, where the architect posts ADRs as issue comments.
- Research: MetaGPT and ChatDev model software development as multi-agent processes with Product Manager, Architect and Engineer roles.

## Differences from related work

- The architect is a human, working in a separate toolchain from the coding agent.
- TOGAF provides the design context beneath the ADRs.
- Conflicts are escalated to a human conversation, not to an architect agent.
- The model is applied to Business Central and Azure. No specific best-practice guidance for this combination was found in the review above, so this niche appears less covered. That is not conclusive.

## Limitations

- The related-work review was a quick search, not a systematic survey. Similar practices may exist that were not found.
- Agents do not follow instructions perfectly. Human PR review remains the safety net.
- The model has not yet been validated on a real project.