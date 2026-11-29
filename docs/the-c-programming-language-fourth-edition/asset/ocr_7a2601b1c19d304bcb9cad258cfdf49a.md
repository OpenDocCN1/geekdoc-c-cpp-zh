linkage and inlining is banned to make life simpler for compiler writers:

```
```cpp
// file1.cpp:
extern inline int g(int i);
int h(int i) { return g(i); } // error : g() undefined in this translation unit
// file2.cpp:
extern inline int g(int i) { return i+1; }
// ...
```
```

We keep inline function definitions consistent by using header files(§15.2.2). For example:

```
```cpp
// h.h:
inline int next(int i) { return i+1; }
// file1.cpp:
#include "h.h"
int h(int i) { return next(i); }
// fine
ptg10564057
// file2.cpp:
#include "h.h"
// ...
```
```