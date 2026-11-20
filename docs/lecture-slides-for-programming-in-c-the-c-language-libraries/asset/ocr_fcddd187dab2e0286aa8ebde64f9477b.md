An implicit conversion from lvalues to rvalues is provided, which can be used in most (but not all) circumstances.

Example:

```
int i = 1;
int j = 2;
int k = i + j;
// operands of + must be rvalues
// i and j converted to rvalues
```