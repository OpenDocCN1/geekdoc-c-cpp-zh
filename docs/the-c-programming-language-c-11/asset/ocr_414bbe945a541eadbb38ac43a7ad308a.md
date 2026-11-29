where $\S\S\S$ is some name unique to the scope in which the namespace is defined. In particular, unnamed namespaces in different translation units are different. As desired, there is no way of naming a member of an unnamed namespace from another translation unit.

# 14.4.9 C Headers

Consider the canonical first C program:

```
```cpp
#include <stdio.h>

int main()
{
    printf("Hello, world!\n");
}
```
```

Breaking this program wouldn't be a good idea. Making standard libraries special cases isn't a good idea either. Consequently, the language rules for namespaces are designed to make it relatively easy to take a program written without namespaces and turn it into a more explicitly structured one using namespaces. In fact, the calculator program ($ 10.2) is an example of this.

One way to provide the standard C I/O facilities in a namespace would be to place the declarations from the C header **stdio.h** in a namespace **std**:

```
```cpp
// cstdio:

namespace std {
    int printf(const char* ...);
    // ...
}
```
```

Given this <**cstdio**>, we could provide backward compatibility by adding a **using**-directive:

```
```cpp
// stdio.h:

#include<cstdio>
using namespace std;
```
```