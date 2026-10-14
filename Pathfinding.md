# Pathfinding

Algorithms: `ASTAR` (default), `DIJKSTRA`, `BFS`, or a custom function.

```ts
const path = calculatePath(tree, "home", "checkout", AppNav.ASTAR, {
  variables: { PRODUCT_ID: "PRODUCT_123" },
  state: { SIGNED_IN: true },
});
```

Use `tryCalculatePath` when no route is expected. Options include `heuristic`, `costFn`, `edgeFilter`, and condition operators. `findReachable(tree, start, options)` lists reachable screens.