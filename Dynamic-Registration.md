# Dynamic registration

Dynamic registration mutates the tree in place and returns the same tree. Use `cloneTree` for an independent copy.

Canonical names:

- `registerScreens`
- `registerEdges`
- `registerActions`
- `unregisterScreens`
- `unregisterEdges`
- `clearDynamic`
- `cloneTree`
- `augmentTree`

Snake-case twins are also accepted. Do not use aliases such as `addScreens` or `registerScreen`.

```ts
const tree = indexTreeFromText(text);
registerScreens(tree, ["p1", "p2"], "item_settings");
registerEdges(tree, [{ from: "cart", to: "cart" }]);
registerActions(tree, "cart", { remove_item: { actions: ["SWIPE"] } });
```

Inputs are arrays. A map of screens or a single edge object is rejected with `INVALID_REGISTRATION`.

Added items are flagged `dynamic`. Remove them with `unregisterScreens`, `unregisterEdges`, or `clearDynamic`. File items cannot be removed.

Validation is all or nothing and matches parsed graph validation. Action types must exist in the tree's schema. Pass `{ diagnostics: "collect" }` to keep valid items when some fail.

## Templates and params

Templates differ through params. Declare `VAR ITEM_ID : string`, use `$ITEM_ID$` on template edges, then register `{ id, params }`. Do not hand-edit cloned edges. Param values rank below route `variables`.

Template copies clone incident edges when `cloneEdges` is true.

## Action nodes

Action nodes perform their actions on the edge into the node (`cart -> remove_item`). The edge back is empty and free. Action nodes can be written in files with `ACTION` and wired the same way.

```text
ACTION remove_item "Remove item"
cart -> remove_item { DO TAP { "target": "Item row" } }
remove_item -> cart { DO SWIPE { "direction": "left" } }
```

`registerActions(screen, { name: { actions: [...] } })` needs a name for each action. Duplicate ids error unless `onDuplicate` is `"skip"` or `"replace"`. Registered actions accept `repeat` as a whole number at least 1 or a `$VAR$` supplied by the route. `repeat` appears on the instruction action.

## Default tree

Without a tree argument, registration uses the shared tree set with `setDefaultTree` or created with `setAsDefault: true`.