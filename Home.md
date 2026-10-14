# Routegraph Wiki

Routegraph is a small TypeScript library for modeling apps as directed graphs of screens. It parses a `.navgraph` file, finds routes with A*, Dijkstra, or BFS, and builds a plain JSON instruction tree.

## Start here

- [[Installation]]
- [[Format]]
- [[Variables]]
- [[Schemas]]
- [[Pathfinding]]
- [[Route-Planning]]
- [[Instructions]]
- [[Extensions]]
- [[Runtime]]
- [[Dynamic-Registration]]
- [[React-Components]]
- [[Scanner-Watcher]]
- [[VSCode-Extension]]
- [[Publishing]]
- [[Release-Notes]]

## Short flow

```ts
import { indexTreeFromText, calculatePath, buildInstructionsSync } from "routegraph";

const tree = indexTreeFromText(graphText);
const path = calculatePath(tree, "home", "cart");
const instructions = buildInstructionsSync(path);
```