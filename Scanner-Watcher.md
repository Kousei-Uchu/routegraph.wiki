# Scanner and watcher

Scanner:

```sh
npm run scan -- src --graph app.navgraph --out proposed.extend.navgraph
```

`tools/scan-app.js` scans TypeScript, JavaScript, TSX, and JSX files for React Navigation, router pushes, screen registrations, and emits a candidate navgraph for review as a diff/patch.

Watcher:

`examples/watcher.tsx` contains a small `NavGraphWatcher` component. Wrap it around the app root in development to print transitions as you navigate. Persist that output as a `.extend.navgraph`, then merge it into the main graph with your own review step.