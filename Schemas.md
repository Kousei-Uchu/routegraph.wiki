# Schemas

A schema declares which action types are valid and what their payloads look like. The default schema covers TAP, LONG_PRESS, TYPE, SWIPE, SCROLL, BACK, WAIT, SET_STATE, and ASSERT.

```json
{
  "schemaVersion": 1,
  "extends": "default",
  "actions": {
    "SCAN_QR": { "required": ["camera"], "properties": { "camera": { "type": "string" } } }
  }
}
```

Load with `indexTree(path, { schema: "./app.navschema" })` or `indexTreeFromText(text, { schema: obj })`. Use `registerSchema` for named inheritance. Redefining an inherited action differently requires `overrides`. Removing one requires `remove`.