# Type Aliases with using Statement

+   - using statement can be used to create alias for existing type
+   - probably preferable to use using statement over typedef
+   - example:

```
using BigInt = long long;
BigInt i; // i has type long long

using CharPtr = char*;
CharPtr p; // p has type char*
```