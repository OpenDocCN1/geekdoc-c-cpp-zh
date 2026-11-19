# EXAMPLE 20.13 src/namespace/namespace1.cc

```
#include "a.h"
#include "b.h"

int main() {
    A::f();
    B::g();
}
```

# Output:

f from A
g from B

The using keyword enables individual members of a namespace to be referenced without scope resolution. The syntax can take two forms:

+   1. The using directive

```
using namespace namespaceName
```

imports the entire namespace into the current scope.

+   2. The using declaration

```
using namespaceName::identifier
```

imports a particular identifier from that namespace into the current scope.

Care must be exercised to make sure that ambiguities are not produced when identifiers are present in more than one included namespace. We show an example of such an ambiguous function call in Example 20.14.

# EXAMPLE 20.14 src/namespace/namespace2.cc

```
#include "a.h"
#include "b.h"

int main() {
    using A::f;
    F();
    using namespace B;
}
```