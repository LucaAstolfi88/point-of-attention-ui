# Defect Marking

Place, move and remove **points of attention** directly on the 3D mesh surface.

![workflow](assets/defect-marking-workflow.svg)

## Behavior

- **Import existing defects**: the component takes the already-known defect list as input and renders them on the model.
- **Add**: click on the surface to drop a new point; the point snaps to the mesh.
- **Move**: drag a point to reposition it on the surface.
- **Remove**: delete a point.
- **Projection**: points are raycast onto the mesh so they stay attached to the geometry regardless of camera.

## Emitted events

- `onDefectAdd`
- `onDefectMove`
- `onDefectRemove`
- `onDefectChange` (aggregated)

Every mutation triggers a new [Render Report](Render-Reports).
