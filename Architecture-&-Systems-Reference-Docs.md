<details>
<summary>Relevant source files</summary>

- `src/domain/models.ts`
- `src/domain/sim/advanceWeek.ts`
- `src/domain/sim/resolve.ts`
- `src/domain/sim/pressurePipeline.ts`
- `src/domain/shared/`
- `src/app/store/gameStore.ts`
- `src/app/store/runTransfer.ts`
- `src/domain/hub/`
- `src/domain/sim/spawn.ts`
- `src/domain/sim/escalation.ts`

</details>

# Architecture & Systems Reference Docs

This page is the primary systems reference for the weekly simulation. It should be read with [Glossary](Glossary), [QA Checklists & Feature Done Criteria](QA-Checklists-&-Feature-Done-Criteria), and [Planning & Roadmap](Planning-&-Roadmap).

## Core Architecture & Entity Relationship Model

### Entity relationship model

| Entity | Canonical code form | Primary role | Relationships |
| --- | --- | --- | --- |
| Agent | `GameState.agents[agentId]` | Individual operational asset with stats, fatigue, vitals, and assignment state. | Belongs to zero or one team, participates in resolution, receives fatigue and injury updates. |
| Team | `GameState.teams[teamId]` | Deployable response unit. | References agents, can be assigned to cases, aggregates readiness and fatigue. |
| Incident | `CaseInstance` in `GameState.cases` | Live operational problem tracked across weeks. | Instantiated from a `CaseTemplate`, may be escalated, assigned, resolved, or used as a pressure source. |
| Mission | Conceptual execution layer materialized as `MissionResult` and weekly case snapshots. | Records the result of a team's response to a case. | Derived from case assignment plus resolution; affects agents, reports, pressure, and follow-up spawns. |
| Hub | `HubState` | Deterministic weekly projection of rumors and opportunities. | Derived from faction standing, legitimacy access state, distortion, and recent report outcomes. |

Source note: the current codebase persists incidents as `CaseInstance` and outcomes as `MissionResult`. There is no separate top-level persisted `Mission` entity.

### State transition and core loop

| Requested loop label | Current implementation anchor | Primary output |
| --- | --- | --- |
| `advanceWeek` pipeline | `advanceWeek(state, overrideNow?)` | One canonical weekly state transition |
| `resolveMissions` | `resolveAssignments` plus `finalizeMissionResults` inside `advanceWeek.ts` | Outcome buckets, agent mutations, mission results |
| `processPressure` | `executePressurePipeline` | `globalPressure`, pressure-threshold incidents |
| `generateIncidents` | follow-up spawning, escalation transitions, pressure-threshold spawning | New or escalated cases |
| `updateHub` | `generateHubState` | `HubState.opportunities`, `HubState.rumors` |

## Systemic Logic & Simulation Modules

### Mission Resolution System

The mission-resolution path is centered on `resolve.ts`, with actual scoring performed through the canonical evaluation path and outcome finalization delayed until weekly settlement.

#### `calculateOperationalStrength`

This label does not exist as a literal exported function in the current codebase. The effective implementation path is:

- `previewResolutionForTeamIds`
- `evaluateCaseResolutionContext`
- party-card, protocol, equipment, support-tag, and raid-coordination adjustments

This stage determines whether the selected team set is viable and what its bounded success or failure odds are.

#### `identifyWeakestLink`

This label is also documentation shorthand. The current code identifies blockers and dominant failure causes through:

- `ValidationResult`
- missing required roles
- missing required tags
- training locks
- support shortfall flags
- performance, equipment, and recon summaries

The result is a deterministic explanation surface rather than a single named weakest-link function.

#### `applyFallout`

Fallout is finalized through:

- `finalizeMissionResultsFromDrafts`
- escalation transitions in `escalation.ts`
- follow-up case spawning in `spawn.ts`
- weekly event and report-note generation in `advanceWeek.ts`

This is where mission-local resolution becomes campaign consequence.

### Pressure Mechanics System

Pressure is processed as a bounded weekly pass:

- unresolved triggers contribute weighted pressure using case-level pressure values
- open, unassigned cases contribute ambient pressure
- pressure decays by the configured response-grid rate before new pressure is applied
- threshold breaches spawn major incidents and attach a dominant `regionTag` where possible

```mermaid
flowchart LR
  A[Open cases]
  B[Unresolved triggers]
  C[Case pressure values]
  D[executePressurePipeline]
  E[globalPressure]
  F[Major incident threshold]
  G[Spawned major incidents]

  A --> C
  B --> C
  C --> D --> E
  E --> F --> G
```

## Persistence & Data Schema

| Concern | Current implementation | Result |
| --- | --- | --- |
| Serialization and run transfer | `exportRun`, `importRun`, `serializeRunExport`, `parseRunExport` | Canonical JSON import/export path |
| Stripping templates | `stripGameTemplates` | Persisted saves do not carry stale code-defined template catalogs |
| Hydration | `hydrateGame` in `runTransfer.ts`, `merge` in `gameStore.ts` | Missing fields are sanitized and live templates are re-injected from current code |
| Versioning | `GAME_STORE_VERSION`, `migratePersistedStore` | Schema changes are migrated explicitly during store rehydration |

Additional persistence rules:

- `rngSeed` and `rngState` are preserved so weekly transitions remain reproducible after reload.
- Weekly reports are persisted with compact snapshots rather than reconstructed from UI state.
- The store owns persistence side effects; the domain engine does not touch browser storage.

## System Mapping: Natural Language to Code Entities

```mermaid
flowchart TD
  A[Market] --> A1[GameState.market in models.ts]
  A1 --> A2[shiftMarket in advanceWeek.ts]

  B[Mission Results] --> B1[MissionResult in models.ts]
  B1 --> B2[finalizeMissionResults in advanceWeek.ts]

  C[Agent Stress] --> C1[Agent fatigue and team fatigueBand summaries]
  C1 --> C2[WeeklyReport.teamStatus in runTransfer.ts]

  D[Faction Standing] --> D1[GameState.factions in models.ts]
  D1 --> D2[generateHubState in hubState.ts]
```

### Resolution thresholds and tuning

| Lever | Code anchor | Current behavior |
| --- | --- | --- |
| Outcome bands | `shared/outcomes.ts` | `-3` catastrophic, `-1` fail, `0..1` partial, `2` success, `3` strong |
| Probability clamp | `resolve.ts` | success chance bounded to `0.05..0.95` |
| Near-miss partial conversion | `resolve.ts` | partial branch opens when success chance reaches `0.7` in probability mode |
| Raid coordination penalty | `resolve.ts`, `GameConfig.raidCoordinationPenaltyPerExtraTeam` | extra raid teams reduce effective score through a bounded penalty |

## Hub Simulation & Incident Generation

### Incident generation pipeline

| Stage | Current implementation | Notes |
| --- | --- | --- |
| Pool building | existing cases plus unresolved triggers and active template catalog | Weekly execution works from live `GameState.cases` and `GameState.templates` |
| Contextual attachment | `regionTag` and pressure source inference in `pressurePipeline.ts` | Pressure-threshold incidents inherit context from dominant unresolved source where possible |
| Escalation | deadline and resolution transitions in `escalation.ts` plus follow-up child spawning in `spawn.ts` | Parent mutation remains owned by `advanceWeek.ts`; child creation remains in `spawn.ts` |

### Hub simulation

| Surface | Current implementation | Notes |
| --- | --- | --- |
| Rumors | `HubRumor[]` in `HubState` | Confidence is shaped by distortion and recent outcomes |
| Contracts | surfaced through `HubOpportunity[]` | The current hub layer does not define a separate `Contract` interface |
| Leads | also surfaced through `HubOpportunity[]` | "Lead" is currently design vocabulary rather than a distinct hub type |

The hub pass currently:

- ranks factions by standing
- projects faction presence into the hub
- gates the first surfaced opportunity by legitimacy sanction level
- lowers or raises confidence based on recent report outcomes

