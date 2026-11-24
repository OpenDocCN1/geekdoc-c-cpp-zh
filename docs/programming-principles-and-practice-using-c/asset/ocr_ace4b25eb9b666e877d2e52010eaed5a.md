# ## 27.4 Free store

C does not provide the **new** and **delete** operators dealing with objects. To use free store, you use functions dealing with memory. The most important functions are defined in the “general utilities” standard header <stdlib.h>:

```
void* malloc(size_t sz);    /* allocate sz bytes */
void free(void* p);         /* deallocate the memory pointed to by p */
void* calloc(size_t n, size_t sz); /* allocate n*sz bytes initialized to 0 */
void* realloc(void* p, size_t sz); /* reallocate the memory pointed to by p to a space of size sz */
```

The typedef size_t is an unsigned type also defined in <stdlib.h>.

Why does malloc() return a void*? Because malloc() has no idea which type of object you want to put in that memory. Initialization is your problem. For example:

```
struct Pair {
    const char* p;
    int val;
};

struct Pair p2 = {"apple", 78};
struct Pair* pp = (struct Pair*) malloc(sizeof(Pair)); /* allocate */
pp->p = "pear";    /* initialize */
pp->val = 42;
```

Note that we cannot write

```
"pp = {"pear", 42};    /* error: not C or C++98 */
```

in either C or C++. However, in C++, we would define a constructor for Pair and write

```
Pair* pp = new Pair("pear", 42);
```

In C (but not C++; see §27.3.4), you can leave out the cast before malloc(), but we don’t recommend that:

```
int* p = malloc(sizeof(int)*n); /* avoid this */
```

Leaving out the cast is quite popular because it saves some typing and because it catches the rare error of (illegally) forgetting to include <stdlib.h> before using

![](bbox=[0.85, 0.34, 0.9, 0.38])