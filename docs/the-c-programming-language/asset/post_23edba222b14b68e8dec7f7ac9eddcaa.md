
Worse, a “file” isn’t a concept that is part of the C++ language definition; there exist implementations that do not store programs in source files.

Consequently, the rule in the standard that says that there must be a unique definition of a class, template, etc., is phrased in a somewhat more complicated and subtle manner. This rule is commonly referred to as the one-definition rule (“the ODR”). That is, two definitions of a class, template, or inline function are accepted as examples of the same unique definition if and only if

- 1. they appear in different translation units, and
- 2. they are token-for-token identical, and
- 3. the meanings of those tokens are the same in both translation units.

For example:

```cpp
// file1.cpp:
struct S { int a; char b; };
void f(S);
```

```cpp
// file2.cpp:
struct S { int a; char b; };
void f(S* p) { /* ... */ }
```

The ODR says that this example is valid and that S refers to the same class in both source files. However, it is unwise to write out a definition twice like that. Someone maintaining file2.cpp will naturally assume that the definition of S in file2.cpp is the only definition of S and so feel free to change it. This could introduce a hard-to-detect error.

The intent of the ODR is to allow inclusion of a class definition in different translation units from a common source file. For example:

```cpp
// s.h:
struct S { int a; char b; };
void f(S);
```

```cpp
// file1.cpp:
#include "s.h"
// use f() here
```

```cpp
// file2.cpp:
#include "s.h"
void f(S* p) { /* ... */ }
```

or graphically:

![](img/5a770be110e10d07c9c365ae98349a20_440_0.png)

Here are examples of the three ways of violating the ODR:

```cpp
// file1.cpp:
struct S1 { int a; char b; };

struct S1 { int a; char b; };   // error: double definition
```

This is an error because a **struct** may not be defined twice in a single translation unit.

```cpp
// file1.cpp:
struct S2 { int a; char b; };

// file2.cpp:
struct S2 { int a; char bb; };   // error
```

This is an error because **S2** is used to name classes that differ in a member name.

```cpp
// file1.cpp:
typedef int X;
struct S3 { X a; char b; };

// file2.cpp:
typedef char X;
struct S3 { X a; char b; }; // error
```

Here the two definitions of **S3** are token-for-token identical, but the example is an error because the meaning of the name X has sneakily been made to differ in the two files.

Checking against inconsistent class definitions in separate translation units is beyond the ability of most C++ implementations. Consequently, declarations that violate the ODR can be a source of subtle errors. Unfortunately, the technique of placing shared definitions in headers and `#include`-ing them doesn't protect against this last form of ODR violation. Local type aliases and macros can change the meaning of `#included` declarations:

```cpp
// s.h:
struct S { Point a; char b; };

// file1.cpp:
#define Point int
#include "s.h"
// ...

// file2.cpp:
class Point { ... };
#include "s.h"
// ...
```

The best defense against this kind of hackery is to make headers as self-contained as possible. For example, if class **Point** had been declared in the **s.h** header, the error would have been detected.

A template definition can be `#included` in several translation units as long as the ODR is adhered to. This applies even to function template definitions and to class templates containing member function definitions.

## 15.2.4 Standard-Library Headers

The facilities of the standard library are presented through a set of standard headers (§4.1.2, §30.2). No suffix is needed for standard-library headers; they are known to be headers because they are included using the `#include<...>` syntax rather than `#include"..."`. The absence of a `.h` suffix does not imply anything about how the header is stored. A header such as `<map>` is usually stored as a text file called `map.h` in some standard directory. On the other hand, standard headers are not required to be stored in a conventional manner. An implementation is allowed to take advantage of knowledge of the standard-library definition to optimize the standard-library implementation and the way standard headers are handled. For example, an implementation might have knowledge of the standard math library (§40.3) built in and treat `#include<cmath>` as a switch that makes the standard math functions available without actually reading any file.

For each C standard-library header `<X.h>`, there is a corresponding standard C++ header `<X>`. For example, `#include<cstdio>` provides what `#include<stdio.h>` does. A typical `stdio.h` will look something like this:

```cpp
#ifdef __cplusplus       // for C++ compilers only (§15.2.5)
namespace std {        // the standard library is defined in namespace std (§4.1.2)
extern "C" {           // stdio functions have C linkage (§15.2.5)
#endif
f ...; f             //
int printf(const char*, ...);
f ...; f             //
#ifdef __cplusplus
}
// ...
using std::printf;    // make printf available in global namespace
// ...
#endif
```

That is, the actual declarations are (most likely) shared, but linkage and namespace issues must be addressed to allow C and C++ to share a header. The macro `__cplusplus` is defined by the C++ compiler (§12.6.2) and can be used to distinguish C++ code from code intended for a C compiler.

## 15.2.5 Linkage to Non-C++ Code

Typically, a C++ program contains parts written in other languages (e.g., C or Fortran). Similarly, it is common for C++ code fragments to be used as parts of programs written mainly in some other language (e.g., Python or MATLAB). Cooperation can be difficult between program fragments written in different languages and even between fragments written in the same language but compiled with different compilers. For example, different languages and different implementations of the same language may differ in their use of machine registers to hold arguments, the layout of arguments put on a stack, the layout of built-in types such as strings and integers, the form of names passed to the compiler to the linker, and the amount of type checking required from the linker. To help, one can specify a *linkage* convention to be used in an `extern` declaration. For example, this declares the C and C++ standard-library function `strcpy()` and specifies that it should be linked according to the (system-specific) C linkage conventions:

```cpp
extern "C" char* strcpy(char*, const char*);
```

The effect of this declaration differs from the effect of the "plain" declaration

```cpp
extern char* strcpy(char*, const char*);
```

only in the linkage convention used for calling strcpy().

The extern "C" directive is particularly useful because of the close relationship between C and C++. Note that the C in extern "C" names a linkage convention and not a language. Often, extern "C" is used to link to Fortran and assembler routines that happen to conform to the conventions of a C implementation.

An extern "C" directive specifies the linkage convention (only) and does not affect the semantics of calls to the function. In particular, a function declared extern "C" still obeys the C++ type-checking and argument conversion rules and not the weaker C rules. For example:

```cpp
extern "C" int f();
```

```cpp
int g()
{
    return f(1); // error: no argument expected
}
```

Adding extern "C" to a lot of declarations can be a nuisance. Consequently, there is a mechanism to specify linkage to a group of declarations. For example:

```cpp
extern "C" {
    char* strcpy(char*, const char*);
    int strcmp(const char*, const char*);
    int strncmp(const char*);
    ...
}
```

This construct, commonly called a linkage block, can be used to enclose a complete C header to make a header suitable for C++ use. For example:

```cpp
extern "C" {
    #include <string.h>
}
```

This technique is commonly used to produce a C++ header from a C header. Alternatively, conditional compilation (§12.6.1) can be used to create a common C and C++ header:

```cpp
#ifdef __cplusplus
extern "C" {
#endif
char* strcpy(char*, const char*);
int strcmp(const char*, const char*);
int strncmp(const char*);
...
#ifdef __cplusplus
}
#endif
```
