# Variables

Types: string, number, boolean, null, object, array, any.

Substitution inside action payload strings:

- `"$NAME$"` alone gives the native typed value.
- `"Product $PRODUCT_ID$"` interpolates text.
- `"$$"` is a literal `$`.

Precedence, lowest to highest:

1. Graph defaults.
2. Route inputs (`variables` option).
3. Runtime values (`runtime` option).

Use `strictVariables: true` to reject undeclared route variables.