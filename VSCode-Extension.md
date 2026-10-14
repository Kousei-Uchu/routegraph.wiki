# VS Code extension

The extension in `packages/vscode` provides diagnostics, completion, hover, go to definition, document symbols, graph preview, route finding, and instruction copy.

Commands:

- `routegraph.showPreview`
- `routegraph.findRoute`
- `routegraph.copyInstructions`

It recognizes screens, variables, edges, conditions, and action types from the active schema, including custom actions and multi step navigation. Dynamic route entries and schemas can be applied through runtime registration before opening the preview.