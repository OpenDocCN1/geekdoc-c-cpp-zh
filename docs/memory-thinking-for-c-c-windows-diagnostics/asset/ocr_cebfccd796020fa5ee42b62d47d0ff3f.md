![](bbox=[0.13, 0.15, 0.87, 0.5])

Function pointer type declarations can be done using the classic `typedef` syntax or via the more modern `using` type alias.

The code examples:

```
typedef int (*PF)(int);
using PF = int (*)(int);
PF func{foo}; func(10);
```