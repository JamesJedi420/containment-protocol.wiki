<details>
<summary>Relevant source files</summary>

- `.cspell.json`
- `.cspell.words.txt`
- `.github/agents/codex.agent.md`
- `.github/instructions/domain-engine.instructions.md`
- `src/domain/models.ts`

</details>

# Glossary

This glossary normalizes project terminology against the codebase and instruction set. It is intended to reduce drift between design language, test language, and implementation language. See also [Architecture & Systems Reference Docs](Architecture-&-Systems-Reference-Docs).

## Core Simulation Concepts

| Term | Definition | Code pointer |
| --- | --- | --- |
| Advance Week | The canonical weekly state transition. All major campaign updates are expected to settle through this pass. | `src/domain/sim/advanceWeek.ts` |
| Deterministic RNG | Seeded random state tracked by `rngSeed` and `rngState`, used for reproducible weekly outcomes and ID generation. | `src/domain/models.ts`, `.github/instructions/domain-engine.instructions.md` |
| Type Change Freeze | Instruction that changes to `src/domain/models.ts` are blocking coordination events and must not be made casually. | `.github/instructions/domain-engine.instructions.md` |
| Pure Sim Function | Domain rule function that operates on passed-in state and does not own storage, UI, or browser side effects. | `.github/agents/codex.agent.md`, `.github/instructions/domain-engine.instructions.md` |

```mermaid
flowchart LR
  A[Input GameState]
  B[advanceWeek]
  C[Updated GameState]
  D[WeeklyReport]
  E[Persisted store]

  A --> B --> C
  C --> D
  C --> E
```

## Game Terms & Entities

### Operational entities

| Term | Current meaning |
| --- | --- |
| Agent / Operative | The codebase canonically uses `Agent`. "Operative" is a project-facing synonym for deployable personnel. |
| Team | A deployable response unit containing one or more agents. |
| Incident | A live `CaseInstance` requiring attention or carrying operational pressure. |
| Mission | The execution of a team's response to a case, recorded as `MissionResult` rather than as a standalone top-level entity. |
| Case Instance | A runtime case instantiated from a `CaseTemplate` and tracked in `GameState.cases`. |

### Resource and progression terms

| Term | Current meaning |
| --- | --- |
| Legitimacy | Canonical access and sanction state used for bounded gating, especially in hub opportunity access. |
| Fabrication | Deterministic production and queue-based material conversion for equipment and supplies. |
| Scouting | Candidate-intel workflow surfaced through recruitment scouting events such as `recruitment.scouting_initiated` and `recruitment.scouting_refined`. |

### Reading the Latest Report

**Latest Report** summarizes a completed campaign week. Its funding, coaching, and fatigue entries describe recorded history, not current balances, assignments, or roster state. For current coaching, follow the link to **Instructor Assignments** in Training Division. A quiet coaching week and incomplete records have different messages.

**Week N totals** are historical. The **Current unresolved cases** section on the Front Desk shows what is still open now, including cases that carried forward unchanged. If the Week N detail page says **No unresolved cases were recorded**, that does not mean the current board is empty. Use **Review triage** or **Review active operation** to check the next action, or open the **Open Cases board** for the full list. See the [first-run guide](https://github.com/JamesJedi420/containment-protocol/blob/9ba921d6e48fd6ea27236c48dbc51266b90c3189/docs/first-run-week-loop.md#review-the-completed-week).

See the published changes for [week-close funding](https://github.com/JamesJedi420/containment-protocol/pull/5112), [weekly coaching assignments](https://github.com/JamesJedi420/containment-protocol/pull/5114), and [week-close team fatigue](https://github.com/JamesJedi420/containment-protocol/pull/5115).

## Pressure & Friction Mechanics

| Term | Definition | Implementation reference |
| --- | --- | --- |
| Bottlenecked | A state where one constrained lane is the dominant limit on clean execution. This is a documentation and UI term rather than a dedicated type. | `.cspell.json`, report and UX docs, `advanceWeek.ts` |
| Overcommitting | Routing more concurrent work than support, readiness, or coordination can sustain without degradation. | `.cspell.json`, coordination threshold logic in `advanceWeek.ts` |
| Double-Escalation | The anti-pattern where both parent mutation and child spawning escalate the same case in one tick. The engine rules explicitly forbid this split. | `.github/instructions/domain-engine.instructions.md`, `spawn.ts`, `advanceWeek.ts` |
| Fatigue Band | Weekly summary bucket for team strain. The current values are `steady`, `strained`, and `critical`. | `src/domain/models.ts`, `runTransfer.ts`, `advanceWeek.ts` |

## System Architecture Terms

### Information and knowledge

| Term | Definition |
| --- | --- |
| Knowledge State | Canonical per-owner, per-subject record of what the institution or a team knows. |
| Distortion | Typed information degradation such as `misleading`, `fragmented`, or `unreliable`. |
| Drilldown | A UI/navigation pattern where a summary surface links to a more specific, state-backed detail surface. The term is project vocabulary rather than a standalone type. |

### Implementation roles

| Role | Ownership boundary | Source |
| --- | --- | --- |
| Codex | Domain logic, simulation, scoring, spawning, store mutation, and engine tests under `src/domain/**` and `src/app/store/**`. | `.github/agents/codex.agent.md` |
| Copilot | Presentational React surfaces, Tailwind-based UI, and component-level copy under `src/features/**` and `src/styles/**`. | `.github/instructions/ui-copilot.instructions.md` |

```mermaid
flowchart LR
  A[Codex]
  B[src/domain/**]
  C[src/app/store/**]
  D[src/domain/models.ts]
  E[Copilot]
  F[src/features/**]
  G[src/styles/**]

  A --> B
  A --> C
  B --> D
  C --> D
  E --> F
  E --> G
  F --> C
```

## Non-Goals & Anti-Patterns

| Anti-pattern | Why it is rejected |
| --- | --- |
| non-deterministic outcomes | Sim paths must not depend on `Math.random()`, hidden timers, or runtime-only counters. |
| UI-driven logic | Components must not own simulation rules or import `src/domain/sim/**` directly. |
| module-level counters | Deterministic IDs are required to come from seeded RNG plus explicit `usedIds`, not global counters. |
| cutscenes | The project is systems-first and institution-facing; static dramatic sequences are not a core delivery target. |

