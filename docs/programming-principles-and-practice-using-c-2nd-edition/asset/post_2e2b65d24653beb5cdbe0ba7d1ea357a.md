
Better still, use a header file:

```
/* in file x.h: */
extern int x;    /* a declaration, not a definition */

/* in file x.c: */
#include "x.h"
int x = 0;       /* the definition */

/* in file y.c: */
#include "x.h"
/* the declaration of x is in the header */
```

Better still, avoid the global variable.

### 27.3.4 C-style casts

In C (and C++), you can explicitly convert a value v to a type T by this minimal notation:

```
(T)v
```

This “C-style cast” or “old-style cast” is belabored by poor typists and sloppy thinkers because it’s minimal and you don’t have to know what it takes to make a T from v. On the other hand, this style of cast is rightfully feared by maintenance programmers because it is just about invisible and leaves no clue about the writer’s intent. The C++ casts (_named casts_ or _template-style casts_; see §A.5.7) were introduced to make explicit type conversion easy to spot (ugly) and specific. In C, you have no choice:

```
int* p = (int*)7;   /* reinterpret bit pattern: reinterpret_cast<int*>(7) */
int x = (int)7.5;   /* truncate double: static_cast<int>(7.5) */
```

```
typedef struct S1 { /* ... */ } S1;
typedef struct S2 { /* ... */ } S2;
S2 a;
const S2 b;         /* uninitialized consts are allowed in C */

S1* p = (S1*)&a;    /* reinterpret bit pattern: reinterpret_cast<S1*>(&a) */
S2* q = (S2*)&b;    /* cast away const: const_cast<S2*>(&b) */
S1* r = (S1*)&b;    /* remove const and change type: probably a bug */
```

We hesitate to recommend a macro (§27.8) even in C, but it may be an idea to express intent like this:

```
#define REINTERPRET_CAST(T,v) ((T)(v))
#define CONST_CAST(T,v) ((T)(v))

S1* p = REINTERPRET_CAST (S1*,&a);
S2* q = CONST_CAST(S2*,&b);
```

This does not give the type checking done by reinterpret_cast and const_cast, but it does make these inherently ugly operations visible and the programmer's intent explicit.

### 27.3.5 Conversion of void*

In C, a void* may be used as the right-hand operand of an assignment to or initialization of a variable of any pointer type; in C++ it may not. For example:

```
void* alloc(size_t x);    /* allocate x bytes */

void f (int n)
{
    int* p = alloc(n*sizeof(int));    /* OK in C; error in C++ */
    /* ... */
}
```

Here, the void* result of alloc() is implicitly converted to an int*. In C++, we would have to rewrite that line to

```
int* p = (int*)alloc(n*sizeof(int));    /* OK in C and C++ */
```

We used the C-style cast (§27.3.4) so that it would be legal in both C and C++. Why is the void*-to-T* implicit conversion illegal in C++? Because such conversions can be unsafe:

```
void f()
{
    char j = 0;
    char* p = &j;
    void* q = p;
    int* pp = q;    /* unsafe: legal in C, error in C++ */
    *pp = 1;    /* overwrite memory starting at &i */
}
```

Here we can't even be sure what memory is overwritten. Maybe j and part of p? Maybe some memory used to manage the call of f() (its stack frame)? Whatever data is being overwritten here, a call of f() is bad news.

Note that (the opposite) conversion of a T* to a void* is perfectly safe – you can't construct nasty examples like the one above for that – and those are allowed in both C and C++.

Unfortunately, implicit void*-to-T* conversions are common in C and possibly the major C/C++ compatibility problem in real code (see §27.4).

### 27.3.6 enum

In C, you can assign an int to an enum without a cast. For example:

```c
enum color { red, blue, green };
int x = green;    /* OK in C and C++ */
enum color col = 7; /* OK in C; error in C++ */
```

One implication of this is that we can use increment (++) and decrement (--) on variables of enumeration type in C. That can be convenient but does imply a hazard:

```c
enum color x = blue;
++x;    /* x becomes green; error in C++ */
++x;    /* x becomes 3; error in C++ */
```

"Falling off the end" of the enumerators may or may not have been what we wanted.

Note that like structure tags, the names of enumerations are in their own namespace, so you have to prefix them with the keyword enum each time you use them:

```c
color c2 = blue;    /* error in C: color not in scope; OK in C++ */
enum color c3 = red;    /* OK */
```

### 27.3.7 Namespaces

There are no namespaces (in the C++ sense of the word) in C. So what do you do when you want to avoid name clashes in large C programs? Typically, people use prefixes or suffixes. For example:

```c
/* Bjarne's */
typedef struct bs_string { /* ... */ } bs_string;    /* Bjarne's string */
typedef int bs_bool;    /* Bjarne's Boolean type */
```

```
/* in pete.h: */
typedef char* pete_string;          /* Pete's string */
typedef char pete_bool;           /* Pete's Boolean type */
```

This technique is so popular that it is usually a bad idea to use one- or two-letter prefixes.

## 27.4 Free store

C does not provide the new and delete operators dealing with objects. To use the free store, you use functions dealing with memory. The most important functions are defined in the “general utilities” standard header <stdlib.h>:

```
void* malloc(size_t sz); /* allocate sz bytes */
void free(void* p); /* deallocate the memory pointed to by p */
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
struct Pair p2 = {"apple",78};
struct Pair* pp = (struct Pair*) malloc(sizeof(Pair)); /* allocate */
pp->p = "pear"; /* initialize */
pp->val = 42;
```

Note that we cannot write

```
*pp = {"pear", 42}; /* error: not C or C++98 */
```

in either C or C++. However, in C++, we would define a constructor for Pair and write

```
Pair* pp = new Pair("pear", 42);
```

In C (but not C++; see §27.3.4), you can leave out the cast before malloc(), but we don't recommend that:

```cpp
int* p = malloc(sizeof(int)*n); /* avoid this */
```

Leaving out the cast is quite popular because it saves some typing and because it catches the rare error of (illegally) forgetting to include <stdlib.h> before using malloc(). However, it can also remove a visual clue that a size was wrongly calculated:

```cpp
p = malloc(sizeof(char)*m); /* probably a bug — no room for m ints */
```

Don't use malloc()/free() in C++ programs; new/delete require no casts, deal with initialization (constructors) and cleanup (destructors), report memory allocation errors (through an exception), and are just as fast. Don't delete an object allocated by malloc() or free() an object allocated by new. For example:

```cpp
int* p = new int[200];
// ...
free(p); // error

X* q = (X*)malloc(n*sizeof(X));
//
delete q; // error
```

This might work, but it is not portable code. Furthermore, for objects with constructors or destructors, mixing C-style and C++-style free-store management is a recipe for disaster.

The realloc() function is typically used for expanding buffers:

```cpp
int max = 1000;
int count = 0;
int c;
char* p = (char*)malloc(max);
while ((c=getchar())!=EOF) { /* read: ignore chars on eof line */
    if (count==max-1) { /* need to expand buffer */
        max += 2*max; /* double the buffer size */
        p = (char*)realloc(p,max);
        if (p==0) quit();
    }
}
p[count++] = c;
```

For an explanation of the C input operations, see §27.6.2 and §B.11.2.

The realloc() function may or may not move the old allocation into newly allocated memory. Don't even think of using realloc() on memory allocated by new.

Using the C++ standard library, the (roughly) equivalent code is

```
vector<char> buf;
char c;
while (cin.get(c)) buf.push_back(c);
```

Refer to the paper "Learning Standard C++ as a New Language" (see the reference list in §27.1) for a more thorough discussion of input and allocation strategies.

## 27.5 C-style strings

In C, a string (often called a C string or a C-style string in C++ literature) is a zero-terminated array of characters. For example:

```
char* p = "asdf";
char s[] = "asdf";
```

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_1078_0.png)

In C, we cannot have member functions, we cannot overload functions, and we cannot define an operator (such as ==) for a struct. It follows that we need a set of (nonmember) functions to manipulate C-style strings. The C and C++ standard libraries provide such functions in <string.h>

```
size_t strlen(const char* s); /* count the characters */
char* strcat(char* s1, const char* s2); /* copy s2 onto the end of s1 */
int strcmp(const char* s1, const char* s2); /* copy lexicographically */
char* strcpy(char* s1, const char* s2); /* copy s2 into s1 */
char* strchr(const char *s, int c); /* find c in s */
char* strstr(const char *s1, const char *s2); /* find s2 in s1 */
char* strncpy(char*, const char*, size_t n); /* strcpy, max n chars */
char* strncat(char*, const char, size_t n); /* strcat with max n chars */
int strncmp(const char*, const char*, size_t n); /* strcmp with max n chars */
```
