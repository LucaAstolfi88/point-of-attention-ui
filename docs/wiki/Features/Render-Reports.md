# Render Reports

On every change, the current render state is exported as **images** — a visual report of the model and its defect points.

![views](assets/render-report-views.svg)

## Views

- **Top** (via dall'alto)
- **Front** (frontale)
- **Isometric** (3D)
- **All faces** (tutte le 4 facce) — top, front, left, right in one batch

## Behavior

- A render is generated **every time a point is added or modified**.
- The report is delivered as data URLs (or blobs) through the `onRenderReport` callback.
- Reports can be configured to a single view or the full four-face set.

## Use case

Versioned, timestamped visual evidence of an inspection state — suitable for tickets, batch records and MES attachments.
