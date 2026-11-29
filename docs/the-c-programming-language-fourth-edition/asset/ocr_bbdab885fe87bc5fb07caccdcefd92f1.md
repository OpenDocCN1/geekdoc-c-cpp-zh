```
namespace B {
void f(char);
// ...
}
```

# Section 14.4.5
Namespaces and Overloading
411

```
// new user.c:
#include "A.h"
#include "B.h"
using namespace A;
using namespace B;
void g()
{
f('a'); // calls the f() from B.h
}
```

Had we wanted to keep user.c completely unchanged, we would have placed the using-directives in the header files. However, it is usually best to avoid using-directives in header files, because putting them there greatly increases the chances of name clashes.

This overloading rule also provides a mechanism for extending libraries. For example, people often wonder why they hav e to explicitly