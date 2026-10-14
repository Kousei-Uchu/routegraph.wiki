# Runtime

The runtime is optional and opt-in.

```ts
const runtime = createRuntime<{ driver: MyDriver }>({
  TAP: ({ action, context }) => context.driver.tap(String(action.data.target)),
});
const result = await runtime.execute(instructions, { context: { driver } });
```

Handlers may be sync or async. Options include timeouts, retries, skipUnhandled, continueOnError, and AbortSignal. A global registry is available through `registerActionHandler`.