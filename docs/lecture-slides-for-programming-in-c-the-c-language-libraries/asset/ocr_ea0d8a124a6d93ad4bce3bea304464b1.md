| Expression | Effect |
|---|---|
| T (a) | copies iterator (copy constructor) |
| *a
a->m | dereference as lvalue (i.e., write only); can only be dereferenced once; cannot dereference at old position |
| ++a | steps forward (returns new position) |
| a++ | steps forward (returns old position) |

+   - not assignable (i.e., no assignment operator)

+   - no comparison operators (i.e., **operator==**, **operator!=**)