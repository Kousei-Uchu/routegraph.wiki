# Installation

```sh
npm install routegraph
```

Node 18 or later is required for tooling. The library itself runs in React Native, browsers, and Node with no runtime dependencies.

## Import styles

```ts
import * as AppNav from "routegraph";
import { indexTreeFromText, calculatePath, buildInstructionsSync } from "routegraph";
```

## React components

```sh
npm install react react-dom
```

```ts
import { NavGraphPreview, NavGraphPlayground } from "routegraph/react";
```

Optional React peer dependencies are declared as optional, so core users do not pay for them.