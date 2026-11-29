
```cpp
int x1 = 1;                    // external linkage: accessible from other translation units
extern const char x2 = 'a';    // external linkage: accessible from other translation units
```

Names that a linker does not see, such as the names of local variables, are said to have *no linkage*.

An `inline` function (§12.1.3, §16.2.8) must be defined identically in every translation unit in which it is used (§15.2.3). Consequently, the following example isn't just bad taste; it is illegal:

```cpp
// file1.cpp:
    inline int f(int i) { return i; }

// file2.cpp:
    inline int f(int i) { return i+1; }
```

Unfortunately, this error is hard for an implementation to catch, and the following – otherwise perfectly logical – combination of external linkage and inlining is banned to make life simpler for compiler writers:

```cpp
// file1.cpp:
    extern inline int g(int i);
    int h(int i) { return g(i); }  // error: g(i) undefined in this translation unit

// file2.cpp:
    extern inline int g(int i) { return i+1; }
    // ...
```

We keep `inline` function definitions consistent by using header files (§15.2.2). For example:

```cpp
// h.h:
    inline int next(int i) { return i+1; }

// file1.cpp:
    #include "h.h"
    int h(int i) { return next(i); }  // fine

// file2.cpp:
    #include "h.h"
    // ...
```

By default, `const` objects (§7.5), `constexpr` objects (§10.4), type aliases (§6.5), and anything declared `static` (§6.3.4) in a namespace scope have internal linkage. Consequently, this example is legal (although potentially confusing):

```cpp
// file1.cpp:
    using T = int;
    const int x = 7;
    constexpr T c2 = x+1;

// file2.cpp:
    using T = double;
    const int x = 8;
    constexpr T c2 = x+9;
```

To ensure consistency, place aliases, `consts`, `constexprs`, and `inlines` in header files (§15.2.2).

A `const` can be given external linkage by an explicit declaration:

```cpp
// file1.cpp:
    extern const int a = 77;

// file2.cpp:
    extern const int a;

    void g()
    {
        cout << a << '\n';
    }
```

Here, `g()` will print `77`.

The techniques for managing template definitions are described in §23.7.

### 15.2.1 File-Local Names

Global variables are in general best avoided because they cause maintenance problems. In particular, it is hard to know where in a program they are used, and they can be a source of data races in multi-threaded programs (§41.2.4), leading to very obscure bugs.

Placing variables in a namespace helps a bit, but such variables are still subject to data races.

If you must use global variables, at least restrict their use to a single source file. This restriction can be achieved in one of two ways:

- 1. Place declarations in an unnamed namespace.
- 2. Declare an entity `static`.

An unnamed namespace (§14.4.8) can be used to make names local to a compilation unit. The effect of an unnamed namespace is very similar to that of internal linkage. For example:

```cpp
// file1.cpp:
    namespace {
        class X { /* ... */ };
        void f();
        int i;
        // ...
    }

// file2.cpp:
    class X { /* ... */ };
    void f();
    int i;
    // ...
```

The function `f()` in `file1.cpp` is not the same function as the `f()` in `file2.cpp`. Having a name local to a translation unit and also using that same name elsewhere for an entity with external linkage is asking for trouble.

The keyword `static` (confusingly) means “use internal linkage” (§44.2.3). That’s an unfortunate leftover from the earliest days of C.

### 15.2.2 Header Files

The types in all declarations of the same object, function, class, etc., must be consistent. Consequently, the source code submitted to the compiler and later linked together must be consistent. One imperfect but simple method of achieving consistency for declarations in different translation units is to `#include` *header files* containing interface information in source files containing executable code and/or data definitions.

The `#include` mechanism is a text manipulation facility for gathering source program fragments together into a single unit (file) for compilation. Consider:

```
#include "to_be_included"
```

The `#include` directive replaces the line in which the `#include` appears with the contents of the file *to be included*. The content of *to be included* should be C++ source text because the compiler will proceed to read it.

To include standard-library headers, use the angle brackets, `<` and `>`, around the name instead of quotes. For example:

```
#include <iostream>    // from standard include directory
#include "myheader.h"  // from current directory
```

Unfortunately, spaces are significant within the `< >` or `" "` of an include directive:

```
#include < iostream >    // will not find <iostream>
```

It seems extravagant to recompile a source file each time it is included somewhere, but the text can be a reasonably dense encoding for program interface information, and the compiler need only analyze details actually used (e.g., template bodies are often not completely analyzed until instantiation time; §26.3). Furthermore, most modern C++ implementations provide some form of (implicit or explicit) precompiling of header files to minimize the work needed to handle repeated compilation of the same header.

As a rule of thumb, a header may contain:

|  |  |
|---|---|
| Named namespaces | `namespace N { /* ... */ }` |
| inline namespaces | `inline namespace N { /* ... */ }` |
| Type definitions | `struct Point { int x, y; };` |
| Template declarations | `template<class T> class Z;` |
| Template definitions | `template<class T> class V { /* ... */ };` |
| Function declarations | `extern int strlen(const char*);` |
| inline function definitions | `inline char get(char* p) { /* ... */ }` |
| constexpr function definitions | `constexpr int fac(int n) { return (n>1) ? n*fac(n-1) : 1; }` |
| Data declarations | `extern int a;` |
| const definitions | `const float pi = 3.141593;` |
| constexpr definitions | `constexpr float pi2 = pi;` |
| Enumerations | `enum class Light { red, yellow, green };` |
| Name declarations | `class Matrix;` |
| Type aliases | `using value_type = long;` |
| Compile-time assertions | static_assert(4<=sizeof(int),"small ints"); |
| Include directives | #include<vector> |
| Macro definitions | #define VERSION 12.03 |
| Conditional compilation directives | #define cplusplus |
| Comments | // check for end of file // |

This rule of thumb for what may be placed in a header is not a language requirement. It is simply a reasonable way of using the `#include` mechanism to express the physical structure of a program. Conversely, a header should never contain:

|  |  |
|---|---|
| Ordinary function definitions | `char get(char* p) {return *p++;}` |
| Data definitions | `int a;` |
| Aggregate definitions | `short tbl[]={ 1, 2, 3 };` |
| Unnamed namespaces | `namespace { /* ... */` |
| using-directives | `using namespace Foo;` |

Including a header containing such definitions will lead to errors or (in the case of the `using`-directive) to confusion. Header files are conventionally suffixed by `.h`, and files containing function or data definitions are suffixed by `.cpp`. They are therefore often referred to as "`.h` files" and "`.cpp` files," respectively. Other conventions, such as `.c`, `.C`, `.cxx`, `.cc`, `.hh`, and `.hpp` are also found. The manual for your compiler will be quite specific about this issue.

The reason for recommending that the definition of simple constants, but not the definition of aggregates, be placed in header files is that it is hard for implementations to avoid replication of aggregates presented in several translation units. Furthermore, the simple cases are far more common and therefore more important for generating good code.

It is wise not to be too clever about the use of `#include`. My recommendations are:

- `#include` only as headers (don't `#include` "ordinary source code containing variable definitions and non-**inline** functions" ).
- `#include` only complete declarations and definitions.
- `#include` only in the global scope, in linkage specification blocks, and in namespace definitions when converting old code (§15.2.4).
- Place all `#includes` before other code to minimize unintended dependencies.
- Avoid macro magic.
- Minimize the use of names (especially aliases) not local to a header in a header.

One of my least favorite activities is tracking down an error caused by a name being macro-substituted into something completely different by a macro defined in an indirectly `#included` header that I have never even heard of.

### 15.2.3 The One-Definition Rule

A given class, enumeration, and template, etc., must be defined exactly once in a program.

From a practical point of view, this means that there must be exactly one definition of, say, a class residing in a single file somewhere. Unfortunately, the language rules cannot be that simple. For example, the definition of a class may be composed through macro expansion (ugh!), and a definition of a class may be textually included in two source files by `#include` directives (§15.2.2).
