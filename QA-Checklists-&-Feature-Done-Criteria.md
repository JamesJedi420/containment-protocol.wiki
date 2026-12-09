<details>
<summary>Relevant source files</summary>

- `src/domain/sim/advanceWeek.ts`
- `src/app/store/gameStore.ts`
- `src/domain/models.ts`
- `src/app/store/runTransfer.ts`
- `src/test/setup.ts`
- `src/domain/sim/spawn.ts`
- `src/domain/sim/pressurePipeline.ts`
- `src/domain/shared/outcomes.ts`
- `src/domain/sim/resolve.ts`
- `src/domain/shared/modifiers.ts`

</details>

# QA Checklists & Feature Done Criteria

This page defines the implementation bar for systems work that enters the weekly simulation. It is intended to be used alongside [Architecture & Systems Reference Docs](Architecture-&-Systems-Reference-Docs) and [Glossary](Glossary).

## Feature Done Criteria

A feature is done only when its rule path is deterministic, its state owner is explicit, its downstream effects are visible in reports or events, and the store can persist and restore the resulting state without drift.

### Technical requirements

| Requirement | Code expectation | Canonical evidence |
| --- | --- | --- |
| Domain purity | Weekly rules remain in domain modules and accept state as input rather than reading UI state or browser globals. | `.github/instructions/domain-engine.instructions.md`, `advanceWeek.ts`, `resolve.ts`, `pressurePipeline.ts`, `spawn.ts` |
| Store orchestration | The store triggers domain transitions and owns persistence, import/export, and rehydration. | `gameStore.ts`, `runTransfer.ts` |
| Type safety | Runtime state conforms to `GameState`, `CaseTemplate`, `MissionResult`, `WeeklyReport`, and shared helper types. Blocking model changes are treated as coordinated changes. | `models.ts`, `.github/instructions/domain-engine.instructions.md` |
| Deterministic persistence | Save, load, export, and rehydrate must preserve `rngSeed`, `rngState`, reports, cases, teams, and canonical configuration without persisting stale template catalogs. | `gameStore.ts`, `runTransfer.ts` |

### Quality gate checklist

| Gate | Pass condition | Evidence path |
| --- | --- | --- |
| Testing coverage | New behavior is covered by system or integration tests for both nominal and degraded paths. | `src/test/sim.*`, integration tests tied to the changed system |
| Logging to `eventLog` | Outcome-relevant changes append operation event drafts and/or weekly report notes. Source note: the current implementation uses `GameState.events` and `WeeklyReport.notes`; `eventLog` is documentation shorthand, not a literal top-level field. | `advanceWeek.ts`, `appendOperationEventDrafts`, `buildWeeklyReportNotes` |
| UI selector-only consumption | UI surfaces consume projections and store state only. They do not import or re-run simulation logic in components. | `.github/instructions/ui-copilot.instructions.md`, `gameStore.ts` |
| `STRICT_TEST_CONSOLE` policy | Test runs must remain free of unexpected `console.warn` and `console.error` output when strict mode is enabled. | `src/test/setup.ts` |

## Integration Testing Expectations

The minimum integration chain is:

`Incident Generation -> Team Assignment -> Mission Resolution -> Pressure Propagation`

Each step must be validated as a state handoff, not as an isolated helper.

### Cross-system flow

| Flow segment | Primary code path | Canonical state change |
| --- | --- | --- |
| Incident Generation | `advanceWeek.ts`, `spawn.ts`, `pressurePipeline.ts` | `GameState.cases`, weekly `newCases`, weekly `spawnedCases` |
| Team Assignment | assignment plus `resolveAssignments` inside `advanceWeek.ts` | `CaseInstance.assignedTeamIds`, `GameState.teams`, `supportShortfall` flags |
| Mission Resolution | `resolve.ts`, `finalizeMissionResultsFromDrafts` | `MissionResult`, case outcome buckets, agent fatigue/injury changes |
| Pressure Propagation | `executePressurePipeline` | `globalPressure`, pressure-threshold incident spawns, weekly notes/events |

### Critical integration tests

| Test area | Required proof | Current code evidence |
| --- | --- | --- |
| Campaign-to-incident hook | Optional campaign extensions can modify the incident packet without breaking the weekly loop contract. | `src/test/campaignToIncidentHook.integration.test.ts`, hook path in `advanceWeek.ts` |
| Agent vitals and performance | Weekly resolution updates vitals, readiness, and performance history from mission outcomes. | `src/test/agentModel.integration.test.ts` |
| Knowledge fusion | Multiple knowledge inputs merge deterministically and surface through case snapshots and reporting. | `src/test/knowledgeState.fusion.test.ts`, `advanceWeek.ts`, `runTransfer.ts` |

```mermaid
flowchart LR
  subgraph Natural_Language
    A[Incident Generation]
    B[Team Assignment]
    C[Mission Resolution]
    D[Pressure Propagation]
  end

  subgraph Code_Entities
    E[advanceWeek.ts]
    F[resolveAssignments]
    G[resolve.ts and missionFinalizationPipeline.ts]
    H[pressurePipeline.ts]
  end

  subgraph State_Entities
    I[GameState.cases]
    J[GameState.teams]
    K[MissionResult and WeeklyReport]
    L[globalPressure and spawnedCases]
  end

  A --> E --> I
  I --> B
  B --> F --> J
  J --> C
  C --> G --> K
  K --> D
  D --> H --> L
```

### Browser-level regression evidence

- **Week-close report return focus:** Open the completed weekly report from its announcement using the keyboard. Browser Back and in-game Back return focus to the original announcement only if it still points to that report; otherwise focus moves to main content. Forward retains main-content focus. See the [Chromium regression](https://github.com/JamesJedi420/containment-protocol/blob/65afaeef6a7c33964453cc781a47d87f3de8a283/e2e/a11y-keyboard-landmarks.spec.ts#L319) for the scripted case.

- **Help keyboard focus:** On the same screen, opening global **Help** with Enter and closing it with Escape should return focus to the Help button. On browser Back or Forward to a different screen, the dialog should close or stay closed and focus should move to the destination's main landmark. See the [Chromium regression at the shipped revision](https://github.com/JamesJedi420/containment-protocol/blob/bd4ffe1867d484eb2390e5762d70eae0bb837946/e2e/reference-library.spec.ts) and the [live verification](https://github.com/JamesJedi420/containment-protocol/pull/5249#lane-c-release-verification).
- **Browser replay evidence:** The [seeded weekly-loop browser test](https://github.com/JamesJedi420/containment-protocol/blob/941d05b58a75d9c6b571851ce759f852af1ad4e4/e2e/milestone2-weekly-loop.spec.ts) compares two fresh contexts. It checks that the deferral warning is visible and available from the keyboard before commitment, then compares the case-specific explanation in the weekly report across both runs. This is evidence for one scripted path, not proof of all campaign outcomes.

## Edge-Case Checklist

### Simulation edge cases

| Edge case | Required behavior | Code anchor |
| --- | --- | --- |
| Empty roster | Resolution preview must block deployment with `no-active-members`, and weekly advancement must not crash when no deployable personnel exist. | `resolve.ts`, `advanceWeek.ts` |
| Maximum pressure | Pressure must remain bounded per tick, and threshold overflow may spawn at most three major incidents before pressure is reduced by the configured threshold. | `pressurePipeline.ts` |
| Tie-breaks | Template picks, IDs, and pressure-triggered spawns must use seeded RNG or stable iteration. No `Math.random()` or module-level sim counters are permitted. | `spawn.ts`, `.github/instructions/domain-engine.instructions.md` |
| Simultaneous expiration | Cases that hit multiple end conditions in one tick must still land in one exclusive outcome bucket only. | `advanceWeek.ts`, `shared/outcomes.ts` |

### Data and persistence edge cases

| Edge case | Required behavior | Code anchor |
| --- | --- | --- |
| Schema mismatch | Load paths must sanitize partial or stale persisted data, re-inject live templates, and migrate versioned store payloads. | `runTransfer.ts`, `gameStore.ts` |
| Circular references | Export/import is a plain JSON contract. Circular state graphs are out of contract and must fail before serialization rather than being partially persisted. | `serializeRunExport`, `parseRunExport` in `runTransfer.ts` |

```mermaid
flowchart TD
  A[CaseInstance]
  B[Assigned teams and agents]
  C[supportShortfall flag]
  D[resolveCase]
  E[Exclusive outcome registrar]
  F[finalizeMissionResultsFromDrafts]
  G[WeeklyReport and events]
  H[executePressurePipeline]
  I[spawn follow-up cases]

  A --> D
  B --> D
  C --> D
  D --> E
  E --> F
  F --> G
  E --> H
  F --> I
```

## Acceptance Criteria Patterns

### Graded Outcome Pattern

Source note: the repository does not export a literal `GradedOutcome` type. The current graded-outcome pattern is composed from `MissionResolutionKind`, `OutcomeBand`, and explanation strings stored in `MissionResult.explanationNotes`.

| Band | Current representation | Required explanation behavior |
| --- | --- | --- |
| Success | `MissionResolutionKind = 'success'` with supporting `OutcomeBand` values such as `success` or `strong` | Must state why the response succeeded cleanly or exceptionally. |
| Partial | `MissionResolutionKind = 'partial'` | Must identify the limiting factor or degraded follow-through cause. |
| Failure | `MissionResolutionKind = 'fail'` or unresolved escalation path | Must identify the blocking cause and any spawned or carried-forward consequences. |

### Bounded Modifier Pattern

Source note: the repository does not export a single `Modifier` alias. The live pattern is `ModifierSource[] -> aggregateModifiers(...) -> ModifierResult`, clamped by `MODIFIER_CAP`.

| Element | Current representation | Rule |
| --- | --- | --- |
| Source | `ModifierSource { source, value }` | Every modifier must retain its origin label for explanation and auditability. |
| Aggregation | `aggregateModifiers` | Totals are summed deterministically from explicit source entries. |
| Clamping | `MODIFIER_CAP = { min: -3, max: 3 }` | Final values are bounded before downstream use. |
| Explanation | `ModifierResult.sources` plus `explainModifiers` | UI and tests can surface the exact contributing sources instead of inventing local rationale. |

