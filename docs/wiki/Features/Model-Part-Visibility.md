# Model Part Visibility

Show or hide **individual parts** of the 3D model to isolate the area under inspection.

![parts](assets/model-part-visibility.svg)

## Behavior

- The model is traversed by named node/part.
- A panel lists each part with an eye toggle.
- Hiding a part removes it from the scene; showing it restores it.
- Visibility state can be driven programmatically via a `parts` prop and is reported back via `onPartVisibilityChange`.

## Use case

Isolating a subassembly or removing an outer casing to reach an internal point of attention — common in MES/quality workflows.
