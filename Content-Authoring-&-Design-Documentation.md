<details>
<summary>Relevant source files</summary>

- `src/domain/models.ts`
- `src/domain/shared/tags.ts`
- `src/domain/shared/outcomes.ts`
- `src/domain/sim/advanceWeek.ts`
- `src/domain/sim/pressurePipeline.ts`
- `src/domain/sim/missionFinalizationPipeline.ts`

</details>

# Content Authoring & Design Documentation

This page ties authored content formats to the weekly simulation and the current UI shell. It is the bridge between [Content Style Guide & Templates](Content-Style-Guide-&-Templates), [UX Design & Navigation Wireframes](UX-Design-&-Navigation-Wireframes), and [Architecture & Systems Reference Docs](Architecture-&-Systems-Reference-Docs).

## Content Strategy & Standards

Content is authored to serve simulation, not the reverse. In current code, mission-bearing content enters the system as `CaseTemplate`, resolves into `CaseInstance`, and exits the weekly pass as `MissionResult` and `WeeklyReport` output.

### Authoring standards

| Content type | Runtime anchor | Authoring requirement |
| --- | --- | --- |
| Missions | `CaseTemplate` -> `CaseInstance` | Write bounded operational directives, requirements, and follow-up consequences. |
| Rumors | hub-facing signal text and confidence-bearing projections | Write short, partial, actionable signals that can tolerate distortion or filtering. |
| Reports | `WeeklyReport` plus note generation in `advanceWeek.ts` | Write concise causal summaries that explain what changed and why. |

### `Bounded Writing`

`Bounded Writing` is the house rule for authored text:

- titles are short and operational
- objectives describe one bounded action
- situations describe only the information needed to route the response
- consequences refer to measurable state changes rather than decorative drama

### Authoring template fields

| Field | Purpose | Typical runtime target |
| --- | --- | --- |
| `title` | Scan-friendly operational label | `CaseTemplate.title`, report summary lines |
| `objective` | One bounded directive | `CaseTemplate.description` or supporting mission copy |
| `situation` | Current condition and timing context | case detail, report or hub detail text |
| `key_constraints` | The limiting factors that QA and routing must be able to trace | requirements, warnings, report explanations |

### Mapping implications to runtime effects

Source note: the requested label `ResultEffect` does not exist as a named exported type in the current codebase. Author-facing implications currently map to:

- `MissionResult.rewards`
- `MissionResult.penalties`
- `MissionResult.spawnedConsequences`
- `WeeklyReport.notes`
- `DistortionState` for bounded information degradation

```mermaid
flowchart LR
  A[Mission authoring brief]
  B[CaseTemplate]
  C[CaseInstance]
  D[MissionResult]
  E[WeeklyReport]
  F[Rumor and report text]
  G[DistortionState]

  A --> B --> C --> D --> E
  F --> E
  G --> C
  G --> E
```

## User Experience & Interface Design

### Shell architecture

The current shell is route-driven and institution-facing:

- `AppShell` owns the global state bar, route labels, and primary or secondary navigation
- the operations desk is the current default entry surface
- reports, agency state, procurement, and reference lookup are separate screens rather than modal overlays

### Navigation map

| Screen | Current anchor | Main question |
| --- | --- | --- |
| Agency | `/agency`, `AgencyPage` | What condition is the organization in right now? |
| Operations | `/`, `OperationsDeskPage` and dashboard projections | What should be routed or advanced this week? |
| Hub | design grouping backed by `HubState` and hub-oriented docs | What opportunities or rumors are surfacing? |
| Procurement | `/markets-suppliers` and `/fabrication` grouped as one procurement domain | What can be acquired, restored, or stabilized before commitment? |
| Reports | `/report`, `ReportPage` | What happened last week, and what now constrains the next one? |
| Reference | `/intel`, `IntelPage` | What canonically known templates, tags, and entities are available for lookup? |

Source note: the current shell exposes more than six route entries. The six-screen model above is the design grouping used by the existing UX documentation.

### Interaction patterns

- Summary -> detail -> action remains the default flow.
- Reports should link back to bottlenecks and affected systems.
- Deployment remains a separate commitment step from triage.
- Reference surfaces stay read-only and should not mutate simulation state.

### Wireframes overview

The current design docs in `ux/` describe the intended high-level wireframes for:

- navigation and shell layout
- mission triage and deployment
- agency condition review
- hub opportunity review
- procurement and support handling
- weekly report browsing

## Systems Architecture Reference

| System | Primary docs | Code references |
| --- | --- | --- |
| Mission Resolution | [Architecture & Systems Reference Docs](Architecture-&-Systems-Reference-Docs), [QA Checklists & Feature Done Criteria](QA-Checklists-&-Feature-Done-Criteria) | `resolve.ts`, `missionFinalizationPipeline.ts`, `advanceWeek.ts` |
| Pressure | [Architecture & Systems Reference Docs](Architecture-&-Systems-Reference-Docs), [Planning & Roadmap](Planning-&-Roadmap) | `pressurePipeline.ts`, `advanceWeek.ts`, `shared/outcomes.ts` |
| Incident Generation | [Architecture & Systems Reference Docs](Architecture-&-Systems-Reference-Docs), [Content Style Guide & Templates](Content-Style-Guide-&-Templates) | `models.ts`, `advanceWeek.ts`, `spawn.ts` |
| Economy/Factions | [Planning & Roadmap](Planning-&-Roadmap), [UX Design & Navigation Wireframes](UX-Design-&-Navigation-Wireframes) | `gameStore.ts`, `models.ts`, hub-facing projections and faction state |

```mermaid
flowchart TD
  A[System design docs]
  B[Template and rules authoring]
  C[advanceWeek]
  D[resolve.ts]
  E[pressurePipeline.ts]
  F[missionFinalizationPipeline.ts]
  G[WeeklyReport and UI surfaces]

  A --> B
  B --> C
  C --> D
  C --> E
  D --> F
  E --> G
  F --> G
```

## Planning & Roadmap

The current planning model is center-outward:

1. Prove the weekly loop.
2. Make institutional capacity matter.
3. Surface causes and bottlenecks.
4. Expand hub, faction, and procurement texture only after the center is stable.

### Seven development phases

| Phase | Focus |
| --- | --- |
| 1 | Core Simulation Foundation |
| 2 | Agency & Operative Lifecycle |
| 3 | Mission Resolution & Incident Loop |
| 4 | Pressure & Strategic Friction |
| 5 | Hub / Factions / Economy |
| 6 | Intelligence & Knowledge |
| 7 | Hardening & Balancing |

### MVP scope

The MVP remains the bounded proof of:

- deterministic weekly advancement
- team and agent readiness cost
- automated mission grading
- persistent save or load continuity
- clear operations and reporting surfaces

### Dependency map

The practical dependency order is:

`state ownership -> weekly loop -> mission consequence -> pressure and recovery -> explanation surfaces -> world reactivity`

The full phase breakdown lives in [Planning & Roadmap](Planning-&-Roadmap).

