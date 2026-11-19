# EXAMPLE 2.12 src/circular/badegg/egg.h

```
[ . . . ]
#include "chicken.h"
class Egg {
public:
    Chicken* getParent();
};
[ . . . ]
```

The problem becomes clear when you look at Example 2.13, which analogously includes egg.h.

# EXAMPLE 2.13 src/circular/badegg/chicken.h

```
[ . . . ]
#include "egg.h"
class Chicken {
public:
    Egg* layEgg();
};
[ . . . ]
```

The preprocessor does not permit circular dependencies such as these. In this example, neither header file needed to include the other. In each case, doing so created an unnecessarily strong dependency between header files.

Under the right conditions, C++ permits you to use a forward class declaration instead of including a particular header.

# EXAMPLE 2.14 src/circular/goodegg/egg.h

```
[ . . . ]
class Chicken;
class Egg {
public:
    Chicken* getParent();
};
[ . . . ]
```

+   1 Forward class declaration.

+   2 Okay in declarations if they are pointers.