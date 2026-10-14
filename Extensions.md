# Extensions

Extensions add data during instruction generation without mutating the graph.

```ts
const narration = defineExtension({
  name: "narration",
  run({ action, to }) { return { text: `tap ${action.data.target} to reach ${to.id}` }; },
});
const out = await buildInstructions(path, { extensions: [narration] });
```

Hooks run in order: action, step, route. Use `dependsOn` to read another extension output. Extensions are trusted local code.<|end|><|start|>write to=assistant<|channel|>analysis<|message|>Created file successfully: routegraph.wiki/Extensions.md