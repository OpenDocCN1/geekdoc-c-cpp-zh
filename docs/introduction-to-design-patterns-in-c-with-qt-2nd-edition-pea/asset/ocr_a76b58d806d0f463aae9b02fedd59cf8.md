```
private:
 int m_First, m_Second;
 static int s_aCount;
};
[ . . . . ]
```

Figure 2.3 shows a UML class diagram for class Thing from Example 2.9.

![](bbox=[0.41, 0.27, 0.59, 0.38])

FIGURE 2.3 UML Class Definition with static

Notice that the static members are underlined in the diagram.
A class member function that does not in any way access the non-static data
members of the class can (and should) be declared static. In Example 2.9, the static
data member is a private counter that keeps track of the number of Thing objects that
exist at any given moment. The public static member function displays the current
value of the static counter.

Each static data member must be initialized (defined) once outside the class definition,
preferably in the corresponding class implementation file.8 Example 2.10 shows
how to initialize and use static members.

# EXAMPLE 2.10 src/statics/static.cpp

```
#include "static.h"
#include <iostream>

int Thing::s_aCount = 0;

Thing::Thing(int a, int b)
 : m_First(a), m_Second(b)
 {
 ++s_Count;
 }
```

*The exception to this rule is a static const int, which can be initialized in the class definition.