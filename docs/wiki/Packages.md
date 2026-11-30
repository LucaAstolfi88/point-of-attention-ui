# Packages & Frameworks

One core engine, four adapters.

![architecture](assets/architecture.svg)

## Package matrix

| Package | Registry | Role |
|---|---|---|
| `@point-of-attention-ui/core` | npm | Three.js engine: scene, model loading, defect model, render/export |
| `@point-of-attention-ui/react` | npm | React wrapper |
| `@point-of-attention-ui/vue` | npm | Vue wrapper |
| `@point-of-attention-ui/angular` | npm | Angular wrapper |
| `PointOfAttention.UI.Blazor` | NuGet | Blazor interop wrapper |

## Design

The **core** package is framework-agnostic and owns the Three.js scene. Adapters only manage the component lifecycle and prop/event binding for their framework. This keeps a single source of truth for rendering and defect logic.

## Back to

- [Home](Home)
