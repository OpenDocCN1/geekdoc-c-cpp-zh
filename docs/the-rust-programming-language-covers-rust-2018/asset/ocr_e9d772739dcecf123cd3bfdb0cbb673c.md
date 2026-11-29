Table B-7 shows symbols that create comments.

**Table B-7: Comments**

| **Symbol** | **Explanation** |
| :--- | :--- |
| `/` | Line comment |
| `//` | Inner line doc comment |
| `///` | Outer line doc comment |
| `/* ... */` | Block comment |
| `/** ... */` | Inner block doc comment |
| `/​** ... */` | Outer block doc comment |


Table B-8 shows symbols that appear in the context of using tuples.

**Table B-8: Tuples**

| **Symbol** | **Explanation** |
| :--- | :--- |
| `()` | Empty tuple (aka unit), both literal and type |
| `(expr)` | Parenthesized expression |
| `(expr,)` | Single-element tuple expression |
| `(type,)` | Single-element tuple type |
| `(expr, ...)` | Tuple expression |
| `(type, ...)` | Tuple type |
| `expr(expr, ...)` | Function call expression; also used to initialize tuple structs and tuple enum variants |
| `ident!(...), ident![{...}], ident![...]` | Macro invocation |
| `expr.0, expr.1, etc.` | Tuple indexing |


Table B-9 shows the contexts in which curly brackets are used.

**Table B-9: Curly Brackets**

| **Context** | **Explanation** |
| :--- | :--- |
| `{...}` | Block expression |
| `type {...}` | struct literal |