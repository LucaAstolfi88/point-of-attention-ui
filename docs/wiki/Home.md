# Point of Attention UI

**3D viewer for visual defect inspection and marking** — framework-agnostic (Three.js) components for React, Vue, Angular and Blazor, ready for MES and production quality control.

Point-of-attention marking on a 3D model, end to end:

1. Load a 3D model (glTF/GLB).
2. Load the list of **already-existing defects** as input.
3. Control the **visibility of individual model parts**.
4. Add, move and remove defect points directly on the mesh surface.
5. Generate a **render report as images** (top, front, isometric, or all faces) on every change.

## Feature overview

| Feature | Description | Diagram |
|---|---|---|
| [Defect Marking](Features/Defect-Marking) | Place, move and remove points of attention on the 3D surface | [![flow](assets/defect-marking-workflow.svg)](Features/Defect-Marking) |
| [Model Part Visibility](Features/Model-Part-Visibility) | Show/hide individual parts of the 3D model | [![parts](assets/model-part-visibility.svg)](Features/Model-Part-Visibility) |
| [Render Reports](Features/Render-Reports) | Export view states as images on every change | [![views](assets/render-report-views.svg)](Features/Render-Reports) |
| [Architecture](Packages) | One core engine, four framework adapters | [![arch](assets/architecture.svg)](Packages) |

## Quick links

- [Getting Started](Getting-Started)
- [Packages & frameworks](Packages)

---

_This wiki lives in `docs/wiki/` and can be mirrored 1:1 to the GitHub wiki repository._
