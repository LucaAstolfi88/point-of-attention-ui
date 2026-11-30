# Getting Started

## Install

The library is split into one **core engine** (Three.js) and thin framework adapters.

```bash
# core (framework-agnostic)
npm install @point-of-attention-ui/core

# React
npm install @point-of-attention-ui/react

# Vue
npm install @point-of-attention-ui/vue

# Angular
npm install @point-of-attention-ui/angular
```

Blazor (NuGet):

```bash
dotnet add package PointOfAttention.UI.Blazor
```

## Minimal usage (React)

```tsx
import { PointOfAttentionViewer } from '@point-of-attention-ui/react';

function App() {
  const defects = [
    { id: 'd1', position: { x: 0.5, y: 1.2, z: -0.4 }, label: 'Scratch' },
  ];

  return (
    <PointOfAttentionViewer
      modelUrl="/models/part.glb"
      defects={defects}
      onDefectChange={(next) => console.log(next)}
      onRenderReport={(views) => console.log(views)} // { top, front, iso, ... }
    />
  );
}
```

## Build & publish

```bash
npm install
npm run build       # builds all JS packages
npm test            # runs the test suite
npm run pack        # produces tarballs ready for publish
```

See [Packages](Packages) for the full package matrix.
