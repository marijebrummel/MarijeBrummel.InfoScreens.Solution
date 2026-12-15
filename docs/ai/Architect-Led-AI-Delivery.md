# Architect-Led AI Delivery

**Principle: Decision Custody.** Agents may execute. Decisions stay in the custody of a human.

## What it is

Architect-Led AI Delivery is a set of basic rules that lets a team work with AI agents without losing responsibility. A human architect owns the design (TOGAF and ADRs). AI agents build only within that design. Work that conflicts with it goes back to a human conversation before anything is built.

It is a label, not an invention. It combines established practices: TOGAF, Architecture Decision Records (ADRs), `AGENTS.md`, and GitHub Issues as a work queue. Others apply similar ideas, often with an agent as the architect. This approach keeps the architect human.

Shorthand: *The architect keeps custody of decisions (Decision Custody). Agents build within them.*

## The five rules

1. **A human owns the design.** The architect works through the design (TOGAF phases) and records each decision as an ADR.
2. **Accepted ADRs are binding.** Only the architect sets an ADR to `accepted`. Agents never do.
3. **Nothing deviates silently.** Any deviation goes through a new ADR (`proposed`) that the architect reviews.
4. **Conflicts go back to the room.** If a feature request or support ticket conflicts with accepted ADRs, work stops until the requester has resolved it with the architect.
5. **Diagrams illustrate, ADRs decide.** If a diagram and an ADR disagree, the ADR applies.

## Roles

| Role | Actor | Responsibility |
|---|---|---|
| Architect | Human | TOGAF files, ADRs, diagrams. Only role that accepts ADRs. |
| Product Owner | Agent or human | Feature requests as GitHub Issues. |
| Support engineer / customer | Agent or human | Support tickets as GitHub Issues. |
| Developer | Human with a coding agent | Builds within accepted ADRs. |

## Flow

1. **Design.** The architect records decisions as ADRs and accepts them.
2. **Handover.** Architecture-dependent development starts when the relevant ADRs are `accepted`. Work that needs no new architecture decision may proceed within the accepted architecture. `AGENTS.md` tells every agent what is binding.
3. **Intake.** Feature requests and support tickets arrive as GitHub Issues.
4. **Conflict check.** No conflict: proceed. Conflict: the requester returns to the room with the architect, and the outcome is a changed request or a new ADR.
5. **Build and review.** The developer builds. PR review checks conformance to the ADRs.

## Repository layout

```
AGENTS.md                     # binding rules for all agents
.github/copilot-instructions.md
CLAUDE.md                     # points to AGENTS.md
docs/
  adr/                        # accepted ADRs are binding
  togaf/                      # ADM phase files (rationale)
  diagrams/                   # Mermaid, illustrative
```

## Why a human architect

Agents follow documentation with confidence, including documentation that is outdated or wrong. A named human owner for the design and for changes prevents the repository from developing a second, drifting source of truth. The back-to-the-room rule keeps accountability for architectural trade-offs with people.

## Related work

- [agent-squad-hq](https://github.com/bera-software/agent-squad-hq): issue, Product Owner, Architect agent (design PR and ADR), Engineer, Reviewer, with human approval gates.
- [Open Software Factory](https://github.com/achisolomon/open-software-factory): Claude Code plugin with PM, architect and developer agents behind approval gates.
- [agent-squad](https://github.com/gzurl/agent-squad/blob/main/SQUAD.md): a CTO/architect role that agrees significant decisions with a human.
- MetaGPT and ChatDev: multi-agent software development with Product Manager, Architect and Engineer roles.

## Applied to Business Central and Azure

The model is platform-independent. In a Business Central project with an Azure component, the TOGAF files and ADRs capture decisions such as the integration approach between Business Central and Azure, extension boundaries, and environment strategy. The same rules apply to any stack.

## Limitations

- Agents do not follow instructions perfectly. Human PR review remains the safety net.
- The related-work list comes from a quick search, not a systematic survey.
- The model has not yet been validated on a real project.
