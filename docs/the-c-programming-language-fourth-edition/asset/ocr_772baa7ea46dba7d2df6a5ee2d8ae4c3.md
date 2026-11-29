```
```cpp
#include "out.cpp"
```
```

This minimizes the chances of the implementation of the templates having undesirable effects on the user code. Unfortunately, it also increases the chances that something in the user code (say, a macro) will have an undesirable effect on the template definitions.

As ever, non-inline, non-template functions and static members (§16.2.12) must have a unique definition in some compilation unit. This implies that such members are best not used for templates that are otherwise included in many translation units. As shown with out(), the definition of a template function may be replicated in different translation units, so beware of contexts that might

# Section 23.7

# Source Code Organization

697

subtly change the meaning of a definition:

```
```cpp
// file user1.cpp:

#include "out.h"

// use out()
```
```

and

```
```cpp
// file user4.cpp:

#define std MyLib

#include "out.c"

// use out()
```
```