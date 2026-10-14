# .navgraph format

```text
NAVGRAPH/2
APP "Example Store"
VAR PRODUCT_ID : string
VAR QUANTITY : number = 1

SCREEN home "Home"
SCREEN cart "Cart"

home -> shop { DO TAP { "target": "Shop" } }
shop -> home { DO BACK {} }
END
```

Rules:

- `NAVGRAPH/2` is required.
- `APP` is optional.
- `VAR NAME : type [= default]`.
- `SCREEN id "Name" [{ json }]`.
- `src -> dst [attrs] { DO TYPE { json } }`.
- Reverse edges are never inferred.
- Costs are non-negative.
EOF