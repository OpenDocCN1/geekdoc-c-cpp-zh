# # Fold Expressions

+   - may want to apply binary operator (such as +) across all elements in parameter pack
+   - fold expression reduces (i.e., folds) parameter pack over binary operator
+   - op: binary operator
+   - E: expression that contains unexpanded parameter pack
+   - I: expression that does not contain unexpanded parameter pack

| Fold | Syntax | Expansion |
|---|---|---|
| unary left | `( ... op E )` | `( (E1 op E2) op ... ) op EN` |
| unary right | `(E op ... )` | `E1 op ( ... op (EN-1 op EN) )` |
| binary left | `(I op ... op E)` | `( ( (I op E1) op E2 ) op ... ) op EN` |
| binary right | `(E op ... op I)` | `E1 op ( ... op (EN-1 op (EN op I) ) )` |

+   - unary fold of empty parameter pack:

| Operator | Value for Empty Parameter Pack |
|---|---|
| `&&` | `true` |
| `||` | `false` |
| `,` | `void()` |