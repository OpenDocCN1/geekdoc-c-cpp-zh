```
{
printf("Hello, world!\n");
}
```

Breaking this program wouldn’t be a good idea. Making standard libraries special cases isn’t a good idea either. Consequently, the language rules for namespaces are designed to make it relatively easy to take a program written without namespaces and turn it into a more explicitly structured one using namespaces. In fact, the calculator program (§10.2) is an example of this.

One way to provide the standard C I/O facilities in a namespace would be to place the declarations from the C header stdio.h in a namespace std:

```
// cstdio:
namespace std {
int printf(const char* ... );
// ...
}
```

Given this <cstdio> , we could provide backward compatibility by adding a using-directive:

```
// stdio.h:
#include<cstdio>
ptg10564057
using namespace std;
```