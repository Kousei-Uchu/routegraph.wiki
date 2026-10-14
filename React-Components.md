# React components

Install React and import from `routegraph/react`.

- `NavGraphPreview`: shows screens and edges.
- `NavGraphPlayground`: pick from/to screens, calculate a route, and inspect generated instructions.

```tsx
import { NavGraphPreview, NavGraphPlayground } from "routegraph/react";

<NavGraphPlayground tree={tree} initialFrom="home" initialTo="checkout" />
```

React and React DOM are optional peer dependencies, so core builds stay small.