# Instruction output

`buildInstructions(path)` is async. `buildInstructionsSync(path)` is the sync twin and throws on async hooks.

Options: `variables`, `runtime`, `extensions`, `extensionVariables`, `onError`, `includeUnresolved`, `strictVariables`.

Output is ordinary JSON with `from`, `to`, `path`, `steps`, `cost`, `extensions`, and `meta`. Narrow actions with `isAction`.