<details>
<summary>Relevant source files</summary>

- `src/domain/models.ts`
- `src/domain/shared/tags.ts`
- `src/domain/shared/outcomes.ts`
- `src/domain/templates/`

</details>

# Content Style Guide & Templates

This page defines the authoring contract for runtime content. It is intended to keep authored text compatible with `CaseTemplate`, shared tags, bounded outcomes, and the weekly resolver. See also [Content Authoring & Design Documentation](Content-Authoring-&-Design-Documentation).

## Content Style Guide

### Core principles

| Principle | Rule | Effect |
| --- | --- | --- |
| institutional distance | Prefer agency, site, incident, and response language over subjective or heroic framing. | Keeps reports and case text compatible with the rest of the simulation. |
| bounded adjectives | Use only enough description to route a decision or explain a risk. | Prevents content from implying mechanics that do not exist. |
| action-oriented | Title and body text should indicate what the institution must do, not only what feels unusual. | Keeps content legible in triage, deployment, and reports. |

### Preferred vocabulary

| Category | Preferred vocabulary |
| --- | --- |
| Success | Nominal, Secured, Stabilized |
| Failure | Critical, Compromised, Breach |
| Unknowns | Anomalous, Unverified |
| Personnel | Assets, Operatives, Entities |

## Content Templates

### Mission template

```md
## Title
[Short operational label]

## Objective
[One bounded directive]

## Situation
[Current condition and timing context]

## Primary task
[Concrete required action]

## Key constraints
- [constraint]
- [constraint]

## Likely requirements
- [tag or role need]
- [support or recon need]

## Success implications
- [clear positive outcome]

## Failure implications
- [clear negative outcome]

## Tags
- [canonical tag]
```

Mission fields should map cleanly to `CaseTemplate.title`, `CaseTemplate.description`, `tags`, `requiredTags`, `requiredRoles`, `preferredTags`, `onFail`, and `onUnresolved`.

### Report template

```md
## Headline summary
[1-3 sentence weekly summary]

## Major outcomes
- [resolved]
- [partial]
- [failed or unresolved]

## Key report notes
- [cause]
- [carryover]

## Next-week implications
- [what now matters]
```

### Rumor template

```md
## Title
[Short surfaced signal]

## Rumor text
[1-3 sentence bounded signal]

## Source profile
[who surfaced it]

## Reliability level
[clear | partial | misleading]

## Implied opportunity or risk
- [reason to route, monitor, or ignore]
```

## Data Flow: From Markdown to Domain Entity

Source note: the current repository registers templates as TypeScript literals inside `src/domain/templates/`; there is no markdown parser in the runtime path. The markdown flow below is therefore an authoring convention, not a live loader.

Source note: the requested labels `templateRegistry` and `MissionInstance` map to `caseTemplates` or `caseTemplateMap` and `CaseInstance` in the current codebase.

```mermaid
flowchart LR
  A[markdown templates]
  B[CaseTemplate]
  C[templateRegistry]
  D[MissionInstance / CaseInstance]
  E[simulation resolver]

  A --> B --> C --> D --> E
```

## Technical Implementation

### Template registration and validation

The template pipeline currently consists of:

- `buildCaseTemplateCatalog`
- `caseTemplates`
- `caseTemplateMap`
- `getCaseTemplateCatalogErrors`
- `getCaseTemplateCatalogDiagnostics`
- `validateKernel`
- family-specific validators in `contentTemplateValidation.ts`

Source note: the requested names `TagRegistry` and `TemplateValidator` are documentation abstractions. The codebase currently exposes the `TAGS` registry and validator functions rather than classes.

```mermaid
classDiagram
  class CaseTemplate {
    +templateId: string
    +title: string
    +description: string
    +tags: string[]
    +requiredTags: string[]
    +preferredTags: string[]
    +onFail: SpawnRule
    +onUnresolved: SpawnRule
  }

  class TagRegistry {
    <<conceptual>>
    +TAGS
    +isValidTagKey()
  }

  class TemplateValidator {
    <<conceptual>>
    +buildCaseTemplateCatalog()
    +getCaseTemplateCatalogErrors()
    +getCaseTemplateCatalogDiagnostics()
    +validateKernel()
  }

  TagRegistry --> CaseTemplate : validates tags
  TemplateValidator --> CaseTemplate : validates structure
```

### Key functions

| Function | Role |
| --- | --- |
| `buildCaseTemplateCatalog` | clones, normalizes, and validates the case catalog before export |
| `getCaseTemplateCatalogErrors` | rejects duplicate IDs, invalid durations, invalid weights, invalid raid bounds, and missing spawn targets |
| `getCaseTemplateCatalogDiagnostics` | reports warnings such as duplicate tags across lists and unreachable templates |
| `validateKernel` | validates shared content-template kernel fields |
| `validateHazardIncident`, `validateProtocolMaterial`, `validateDoctrinePlaybook` | family-specific content validation |

## Authoring Guardrails

| Guardrail | Requirement |
| --- | --- |
| no dynamic calculation in templates | Templates remain pure data. Do not encode runtime math or branching logic in authored prose or content objects. |
| tag strictness | Use only canonical tags defined in `tags.ts`. Freeform tags create unreachable or untestable routing states. |
| outcome bucketing | Author all three player-facing result bands: success, partial, and failure. Runtime helpers also expose `strong` and `catastrophic`, but authors must at minimum cover the standard operational bands. |

## Visual sourcing for contributors

- Reuse approved project art when it fits. For textures, lighting references (HDRIs), or stock props, [the Poly Haven sourcing guide](https://github.com/JamesJedi420/containment-protocol/blob/7fa67645a567fe7be54e8db7d508ce50dfc15c62/docs/scenario-integration.md#poly-haven-inputs-for-game-art) explains how to check the asset rights and record the source, author, selected variant and edits. A sourced reference is not an approved game asset.
- For standard interface symbols, reuse a suitable Lucide icon first. If you need an Iconify alternative, check the collection license, include any required notice, and bundle the SVG locally. See [UI icon sourcing](https://github.com/JamesJedi420/containment-protocol/blob/8dbfe2cce8e2b53840a119cbe291d860d4c59338/docs/agent-operating-manual.md) for the project convention.
