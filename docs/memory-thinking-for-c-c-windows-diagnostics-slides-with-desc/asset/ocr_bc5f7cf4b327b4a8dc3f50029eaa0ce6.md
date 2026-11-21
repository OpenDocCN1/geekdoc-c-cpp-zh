# # Function Overloading

+   - Different from overriding
+   - Name mangling in symbol files (cvdump)
+   - int funco (int i);
+   - int funco (int i, int j);
+   - int funco (long &rl);

Function overloading allows reusing the same function names for functions with different numbers and types of parameters.

# cvdump

https://github.com/microsoft/microsoft-pdb

The code example:

```
int funco (int i);
int funco (int i, int j);
int funco (long &rl);
```