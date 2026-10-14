# Dynamic registration

Add screens, edges, actions, or fork a tree at runtime. Original trees are never mutated.

```ts
import { registerScreens, addEdges, addActions, cloneTree } from "routegraph";

const base = indexTreeFromText(text);
const withSettings = registerScreens(base, ["product_1", "product_2"], "item_settings");

const ready = addEdges(withSettings, {
  from: "cart",
  to: "cart",
  actions: [{ type: "REMOVE_ITEM", data: { target: "product_1" } }],
});
```

When a template screen id is given, the new screen id looks like `item_settings:product_1`. Incident edges are cloned by default. Instance methods such as `tree.registerScreens(...)` and snake_case aliases such as `register_screens` are also available.