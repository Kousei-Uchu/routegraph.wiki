# Route planning

Recovery is the app's job. The app passes the current screen and the stops to `planRoute(tree, from, waypoints, options)` and gets one path and one instructions object.

```ts
const plan = planRoute(tree, "cart", ["remove_item", "cart"], { variables });
if (!plan.ok) {
  console.error(plan.leg, plan.message);
} else {
  // plan.path and plan.instructions
}
```

`plan.ok` is false when a leg fails, and the failed leg is named. Do not look for position tracking or off-track detection in routegraph, and do not stitch legs by hand. Route waypoints may include action nodes.