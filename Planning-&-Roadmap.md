<details>
<summary>Relevant source files</summary>

- `src/domain/sim/advanceWeek.ts`
- `src/domain/models.ts`
- `src/domain/agent/`
- `src/domain/recruitment/`
- `src/domain/sim/resolve.ts`
- `src/domain/sim/spawn.ts`
- `src/domain/sim/pressurePipeline.ts`
- `src/domain/factions.ts`
- `src/domain/economy.ts`
- `src/domain/knowledge.ts`
- `src/app/store/gameStore.ts`
- `src/app/store/runTransfer.ts`

</details>

# Planning & Roadmap

This page sequences the codebase from core simulation trust outward. It complements [Architecture & Systems Reference Docs](Architecture-&-Systems-Reference-Docs), [QA Checklists & Feature Done Criteria](QA-Checklists-&-Feature-Done-Criteria), and [UX Design & Navigation Wireframes](UX-Design-&-Navigation-Wireframes).

## Development Phases & Roadmap

| Phase | Goal | Key modules |
| --- | --- | --- |
| 1. Core Simulation Foundation | Establish canonical state ownership, deterministic weekly processing, and persistence boundaries. | `models.ts`, `advanceWeek.ts`, `gameStore.ts`, `runTransfer.ts` |
| 2. Agency & Operative Lifecycle | Make agent readiness, injury, fatigue, recruitment, and assignment state carry across weeks. | `src/domain/agent/`, `src/domain/recruitment/`, team and store mutation paths |
| 3. Mission Resolution & Incident Loop | Make the incident-to-assignment-to-outcome loop playable and explainable. | `resolve.ts`, `spawn.ts`, `advanceWeek.ts` |
| 4. Pressure & Strategic Friction | Convert unresolved work into durable pressure, overload, and future incident risk. | `pressurePipeline.ts`, `advanceWeek.ts`, faction pressure hooks |
| 5. Hub / Factions / Economy | Make standing, procurement, and external opportunity quality materially affect planning. | `factions.ts`, `economy.ts`, store and hub-facing projections |
| 6. Intelligence & Knowledge | Turn observation, scouting, and knowledge fusion into reusable institutional state. | `knowledge.ts`, recruitment scouting flows, report snapshots |
| 7. Hardening & Balancing | Lock determinism, persistence safety, and threshold tuning before wider content growth. | tests, `advanceWeek.ts`, `runTransfer.ts`, config-driven tuning |

## Build Philosophy: Center-Outward

The domain engine is the source of truth. Planning starts from the weekly resolver, then expands into store orchestration, then finally into UI shells and content breadth.

```mermaid
flowchart LR
  A[advanceWeek]
  B[resolve]
  C[pressurePipeline]
  D[gameStore]
  E[UI]

  A --> B
  A --> C
  B --> D
  C --> D
  D --> E
```

Practical rule:

- prove weekly progression first
- prove assignment and resolution next
- make pressure, recovery, and procurement meaningful before expanding surface count

## MVP Scope

| MVP requirement | Current implementation anchor | Why it is required |
| --- | --- | --- |
| deterministic `advanceWeek` | `advanceWeek.ts`, determinism tests, seeded store state | weekly planning must be reproducible |
| basic agent stats / fatigue / injury | `src/domain/agent/`, mission resolution and recovery paths | institutional cost must persist |
| automated tag-based resolution | `CaseTemplate` requirements plus preview and resolution validation | team composition must matter without manual adjudication |
| JSON save/load | `runTransfer.ts`, persisted store middleware | campaign continuity and QA fixture reuse |
| Operations Desk & Weekly Report UI | dashboard, report pages, `AppShell` | player must be able to plan, advance, and review one full week |

## Milestones & Exit Conditions

| Milestone | Exit condition | Status note |
| --- | --- | --- |
| `The First Month` | Four consecutive weekly transitions complete without crash, and the `advanceWeek` suite is fully green. | This is a QA milestone, not a hardcoded game rule. |
| `Pressure Death` | Campaign failure triggers when legitimacy collapses to zero or equivalent institutional authority loss is formalized. | Source gap: this is currently a roadmap target, not an implemented game-over rule. The current code ends runs on all-resolved or case-capacity breach conditions. |

```mermaid
flowchart TD
  P1[Phase 1]
  P2[Phase 2]
  P3[Phase 3]
  P4[Phase 4]
  P5[Phase 5]
  P6[Phase 6]
  P7[Phase 7]

  F1[models.ts\nadvanceWeek.ts\ngameStore.ts\nrunTransfer.ts]
  F2[src/domain/agent/\nsrc/domain/recruitment/]
  F3[resolve.ts\nspawn.ts]
  F4[pressurePipeline.ts]
  F5[factions.ts\neconomy.ts]
  F6[knowledge.ts]
  F7[test and tuning passes]

  P1 --> F1
  P2 --> F2
  P3 --> F3
  P4 --> F4
  P5 --> F5
  P6 --> F6
  P7 --> F7
```

