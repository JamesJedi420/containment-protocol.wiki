<details>
<summary>Relevant source files</summary>

- `src/features/`
- `ux/`

</details>

# UX Design & Navigation Wireframes

This page translates the current UI shell, route structure, and UX design notes into one reference. It should be used with [Content Authoring & Design Documentation](Content-Authoring-&-Design-Documentation) and [Architecture & Systems Reference Docs](Architecture-&-Systems-Reference-Docs).

## Navigation Architecture & Shell Layout

### Six primary screens

| Screen | Current implementation anchor | Main question |
| --- | --- | --- |
| Agency | `AgencyPage`, `/agency` | What can the institution sustain this week? |
| Operations | `OperationsDeskPage` and dashboard projections, `/` | What work is active, urgent, or ready to commit? |
| Hub | design grouping backed by hub specs and opportunity projections | What signals, rumors, or leads are surfacing? |
| Procurement | `MarketPage` and `FabricationPage` grouped as one material-support surface | What must be bought, repaired, or stabilized? |
| Reports | `ReportPage`, `/report` | What happened, why, and what now constrains the next week? |
| Reference | `IntelPage`, `/intel` | What templates, tags, and known entities can be inspected without mutating state? |

Source note: the live shell exposes more route entries than this table. The six-screen model is the design grouping used by the `ux/` documentation set.

### Local Main Menu

From the Operations Desk, choose **Main Menu** (`/main-menu`). It opens the shared **Settings** and enables **Continue** when the active campaign can be verified against its local save. Continue returns to the same campaign at the Operations Desk. If the save cannot be confirmed, the menu leaves it untouched.

If **Continue** is unavailable, the menu explains why, including when a previously detected save can no longer be verified. You can still Tab to **Settings**. See [the Continue accessibility update](https://github.com/JamesJedi420/containment-protocol/pull/5151).

Choose **Exit** for browser-specific guidance: close the tab to leave the game. To stay, select **Stay in game** or press Escape; focus returns to **Exit**. Opening or dismissing the dialog does not change the campaign save. See [the Exit update](https://github.com/JamesJedi420/containment-protocol/pull/5152) and [its Pages deployment](https://github.com/JamesJedi420/containment-protocol/actions/runs/46158784489) (`fac16fd1`).

The default route (`/`) remains the Operations Desk. This is the local menu and resume flow, not a full campaign-start flow. See [the merged Main Menu change](https://github.com/JamesJedi420/containment-protocol/pull/5099) and [the corresponding Pages deployment](https://github.com/JamesJedi420/containment-protocol/actions/runs/45386473488) (`7667f198`).

### Placement of the `advanceWeek` interaction

`advanceWeek` is currently exposed in the Operations desk inside the `Simulation controls` panel on `DashboardPage`. The action flows through `useGameStore().advanceWeek()`, which calls the canonical domain transition in `src/domain/sim/advanceWeek.ts`.

```mermaid
flowchart TD
  A[AppShell]
  B[GlobalStateBar]
  C[Primary and secondary nav]
  D[Operations Desk]
  E[Simulation controls]
  F[advanceWeek button]
  G[useGameStore.advanceWeek]
  H[advanceWeek.ts]

  A --> B
  A --> C
  C --> D
  D --> E --> F --> G --> H
```

## Primary Feature Wireframes

### Operations Desk & Mission Triage

Current implementation and design notes converge on three major elements:

- triage panel: priority queue, at-risk teams, and case views
- deployment flow: assign team, review warnings, then advance the week to resolve
- data flow: projections are built before render and then consumed as presentational UI

Representative wireframe:

```text
+-----------------------------------------------------------+
| Operations Desk                                           |
+----------------------+------------------------------------+
| Priority queue       | Selected case                      |
| - open case          | stage / deadline / warnings        |
| - contract or lead   | recommended team or blocker        |
| - follow-up case     | assign / inspect / defer           |
+----------------------+------------------------------------+
| At-risk teams        | Latest report and event feed       |
+-----------------------------------------------------------+
```

#### Keyboard navigation: opening and returning from the first intel dossier

In the first-dossier triage panel on **Cases**, activate **Open intel dossier** to inspect the dossier in **Intel**. Use the game's **Back** button or your browser's Back command to return to the same Cases entry. Keyboard focus returns to **Open intel dossier**, so you can press Tab to continue through the triage controls instead of starting at the case filters.

This focus behavior is specific to returning to the Cases entry that opened the dossier. Going Back does not change your campaign save. See the [merged navigation change](https://github.com/JamesJedi420/containment-protocol/pull/5160) and the [verified public deployment](https://github.com/JamesJedi420/containment-protocol/actions/runs/46259549190).

#### Keyboard navigation: returning from a weekly report

On the **Front Desk**, open **Latest Report → All reports**. From the **Weekly reports** archive, activate a week link to open its dossier. Use the game's **Back** button or your browser's Back command to return to the archive. Keyboard focus returns to the same week link, so Tab continues from that row. Returning from the archive to the Front Desk restores focus to **All reports**.

These are two separate return steps. See the [Front Desk shortcut fix](https://github.com/JamesJedi420/containment-protocol/pull/5181), the [archive row fix](https://github.com/JamesJedi420/containment-protocol/pull/5182), and the [verified public deployment](https://github.com/JamesJedi420/containment-protocol/actions/runs/46677051252).

### Agency Strategic View

The current `AgencyPage` surfaces rollups and status panels rather than literal charts:

- pressure and cadence summaries
- faction standing and top-actor list
- governance, territorial, and supply-network summaries

Source note: the requested "pressure graphs" are not yet implemented as graph widgets in the current code. The present UI uses metric cards and summary lines.

### Hub & Procurement views

The design docs treat Hub and Procurement as separate planning surfaces:

- Hub emphasizes rumors, leads, opportunity conversion, and filtered signals.
- Procurement emphasizes funding, market pressure, fabrication, and recovery blockers.

Current implementation anchor:

- Hub behavior is currently specified more strongly in docs than in a dedicated screen.
- Procurement is concretely implemented through `MarketPage` and `FabricationPage`.

## Interaction Patterns & Anti-Patterns

### Patterns

| Pattern | Current use |
| --- | --- |
| state-driven UI | Components consume store state and projection helpers instead of computing simulation rules locally. |
| optimistic updates | Store actions update local game state immediately because there is no remote round trip in the current architecture. |
| contextual tooltips | Pages use compact explanatory labels, metric subtitles, and targeted `title` attributes to attach cause to summary data. |

### Anti-patterns

| Anti-pattern | Why it is rejected |
| --- | --- |
| deep nesting | Core weekly actions should stay within one or two steps from the shell. |
| parallel truths | Mission, pressure, and readiness logic must not be reimplemented separately in each screen. |
| hidden advance button | Weekly advancement is a primary control and must remain visible from the operations shell. |

## Technical Mapping: UI to Domain

```mermaid
flowchart LR
  A[UI Layer]
  B[Projection Layer]
  C[Store Layer]
  D[Domain Layer]

  A --> B --> C --> D
```

Typical mapping examples:

- UI Layer: `DashboardPage`, `AgencyPage`, `MarketPage`, `ReportPage`, `IntelPage`
- Projection Layer: dashboard, report, market, and intel view helpers
- Store Layer: `useGameStore`
- Domain Layer: `advanceWeek`, assignment, production, market, and report builders

## Deployment Flow Detail

Source note: the current codebase separates assignment from weekly resolution. There is no standalone `deployMission()` command; commitment is represented by assignment plus the next `advanceWeek` tick.

| Step | Current code entities | Validation logic |
| --- | --- | --- |
| Select Incident | dashboard case projections, case detail routes, triage docs | case must not already be resolved and must have remaining assignment capacity |
| Select Team | `previewCaseOutcome`, `previewResolutionForTeamIds` | blocks on already committed teams, training locks, missing roles, missing tags, or no active members |
| Verify Loadout | `ResolutionPreview.validation`, `equipmentSummary`, `reconSummary`, team and market surfaces | exposes readiness, equipment, recon, and hard-gate warnings before commitment |
| Commit | `useGameStore.assign` -> `assignTeam`; later `useGameStore.advanceWeek` | assignment updates case/team state, then weekly resolve settles outcomes |

```mermaid
sequenceDiagram
  actor User
  participant UI as Operations UI
  participant Store as useGameStore
  participant Assign as assignTeam
  participant Week as advanceWeek
  participant Resolve as resolveAssignments and resolveCase
  participant Report as WeeklyReport

  User->>UI: Select incident
  User->>UI: Select team
  UI->>UI: previewCaseOutcome()
  User->>Store: Commit assignment
  Store->>Assign: assign(caseId, teamId)
  Assign-->>Store: updated GameState
  User->>Store: advanceWeek()
  Store->>Week: advanceWeek(game)
  Week->>Resolve: resolve assigned cases
  Resolve-->>Week: mission outcomes
  Week->>Report: build weekly report
  Report-->>Store: updated GameState
```

