# Publishing

Core package:

```sh
npm run typecheck
npm test
npm run build
npm publish
```

VS Code extension:

```sh
cd packages/vscode
npm install
vsce package
vsce publish
```

Wiki publishing: clone `routegraph.wiki`, copy these markdown pages, commit, and push. Markdown file names become wiki page titles. Use `_Sidebar.md` for navigation.<|end|><|start|>write to=assistant<|channel|>analysis<|message|>Created file successfully: routegraph.wiki/Publishing.md