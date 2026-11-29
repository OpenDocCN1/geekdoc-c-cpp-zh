```
```cpp
void f(int);
// ...
// old B.h:
void f(char);
// ...
// old user.c:
#include "A.h"
#include "B.h"
void g()
{
f('a'); // calls the f() from B.h
}
ptg10564057
```
```

This program can be upgraded to a version using namespaces without changing the actual code:

```
```cpp
// new A.h:
namespace A {
void f(int);
// ...
}
// new B.h:
```
```