
```cpp
void bar(A<T> *p) {
    foo(p); // ill-formed; previously well-formed
}
```

## C.4.7 Clause 15: exception handling

### 15.4
Change: Remove dynamic exception specifications.
Rationale: Dynamic exception specifications were a deprecated feature that was complex and brittle in use. They interacted badly with the type system, which became a more significant issue in this International Standard where (non-dynamic) exception specifications are part of the function type.
Effect on original feature: A valid C++ 2014 function declaration, member function declaration, function pointer declaration, or function reference declaration, if it has a potentially throwing dynamic exception specification, will be rejected as ill-formed in this International Standard. Violating a non-throwing dynamic exception specification will call terminate rather than unexpected and might not perform stack unwinding prior to such a call.

## C.4.8 Clause 17: library introduction

### 17.5.4.2.3
Change: New reserved namespaces.
Rationale: Reserve namespaces for future revisions of the standard library that might otherwise be incompatible with existing programs.
Effect on original feature: The global namespaces std followed by an arbitrary sequence of digits is reserved for future standardization. Valid C++ 2014 code that uses such a top-level namespace, e.g., std2, may be invalid in this International Standard.

## C.4.9 Clause 20: general utilities library

### 20.14.13
Change: Constructors taking allocators removed.
Rationale: No implementation consensus.
Effect on original feature: Valid C++ 2014 code may fail to compile or may change meaning in this International Standard. Specifically, constructing a std::function with an allocator is ill-formed and uses-allocator construction will not pass an allocator to std::function constructors in this International Standard.

## C.4.10 Clause 21: strings library

### 21.3.2
Change: Non-const .data() member added.
Rationale: The lack of a non-const .data() differed from the similar member of std::vector. This change regulates behavior for this International Standard.
Effect on original feature: Overloaded functions which have differing code paths for char* and const char* arguments will execute differently when called with a non-const string's .data() member in this International Standard.

```cpp
int f(char *) = delete;
int f(const char *);
string s;
int x = f(s.data()); // ill-formed; previously well-formed
```

## C.4.11 Clause 23: containers library

### 23.2.6
Change: Requirements change:
Rationale: Increase portability, clarification of associative container requirements.
Effect on original feature: Valid C++ 2014 code that attempts to use associative containers having a comparison object with non-const function call operator may fail to compile in this International Standard:

```cpp
#include <set>

struct compare
{
    bool operator()(int a, int b)
    {
        return a < b;
    }
};

int main() {
    const std::set<int, compare> s;
    s.find(0);
}
```

## C.4.12 Annex D: compatibility features [diff.cpp14.depr]

**Change:** The class templates auto_ptr, unary_function, and binary_function, the function templates random_shuffle, and the function templates (and their return types) ptr_fun, mem_fun, mem_fun_ref, bind1st, and bind2nd are not defined.

**Rationale:** Superseded by new features.

**Effect on original feature:** Valid C++ 2014 code that uses these class templates and function templates may fail to compile in this International Standard.

**Change:** Remove old iostreams members [depr.ios.members].

**Rationale:** Redundant feature for compatibility with pre-standard code has served its time.

**Effect on original feature:** A valid C++ 2014 program using these identifiers may be ill-formed in this International Standard.

## C.5 C standard library [diff.library]

- 1 This subclause summarizes the explicit changes in headers, definitions, declarations, or behavior between the C standard library in the C standard and the parts of the C++ standard library that were included from the C standard library.

## C.5.1 Modifications to headers [diff.mods.to.headers]

- 1 For compatibility with the C standard library, the C++ standard library provides the C headers enumerated in D.4, but their use is deprecated in C++.

- 2 There are no C++ headers for the C headers <stdatomic.h>, <stdnoreturn.h>, and <threads.h>, nor are the C headers themselves part of C++.

- 3 The headers <complex> (26.5.11) and <ctgmath> (26.9.6), as well as their corresponding C headers <complex.h> and <tgmath.h>, do not contain any of the content from the C standard library and instead merely include other headers from the C++ standard library.

- 4 The headers <ciso646>, <cstdalign>, <cstdbool> (18.10.4), and <cstdcomplex> (18.10.3) are meaningless in C++. Use of the C++ headers <complex>, <cstdalign>, <cstdbool>, and <ctgmath> is deprecated (D.4).

## C.5.2 Modifications to definitions

### C.5.2.1 Types char16_t and char32_t

- 1 The types char16_t and char32_t are distinct types rather than typedefs to existing integral types. The tokens char16_t and char32_t are keywords in this International Standard (2.11). They do not appear as macro names defined in <cuchar> (21.5.5).

### C.5.2.2 Type wchar_t

- 1 The type wchar_t is a distinct type rather than a typedef to an existing integral type. The token wchar_t is a keyword in this International Standard (2.11). It does not appear as a type name defined in any of <cstddef> (18.2.1), <cstdint> (18.2.2), or <cwchar> (21.5.4).

### C.5.2.3 Header <assert.h>

- 1 The token static_assert is a keyword in this International Standard (2.11). It does not appear as a macro name defined in <cassert> (19.3.1).

### C.5.2.4 Header <iso646.h>

- 1 The tokens and, and_eq, bitand, bitor, compl, not_eq, not, or, or_eq, xor, and xor_eq are keywords in this International Standard (2.11). They do not appear as macro names defined in <ciso646>.

### C.5.2.5 Header <stdalign.h>

- 1 The token alignas is a keyword in this International Standard (2.11). It does not appear as a macro name defined in <cstdalign> (18.10.4).

### C.5.2.6 Header <stdbool.h>

- 1 The tokens bool, true, and false are keywords in this International Standard (2.11). They do not appear as macro names defined in <cstdbool> (18.10.3).

### C.5.2.7 Macro NULL

- 1 The macro NULL, defined in any of <clocale> (22.6), <cstddef> (18.2.1), <cstdio> (27.11.1), <cstdlib> (18.2.2), <cstring> (21.5.3), <ctime> (20.17.8), or <cwchar> (21.5.4), is an implementation-defined C++ null pointer constant in this International Standard (18.2).

## C.5.3 Modifications to declarations

- 1 Header <cstring> (21.5.3): The following functions have different declarations:
  - (1.1) strchr
  - (1.2) strpbrk
  - (1.3) strrchr
  - (1.4) strstr
  - (1.5) memchr

Subclause 21.5.3 describes the changes.

- 2 Header <cwchar> (21.5.4): The following functions have different declarations:
  - (2.1) wcschr
  - (2.2) wcspbrk
  - (2.3) wcsrchr
  - (2.4) wcsstr
  - (2.5) wmemchr

Subclause 21.5.4 describes the changes.

Header <cstddef> (18.2.1) declares the name nullptr_t in addition to the names declared in <stddef.h> in the C standard library.

## C.5.4 Modifications to behavior [diff.mods.to.behavior]

Header <cstdlib> (18.2.2): The following functions have different behavior:

- atexit
- exit
- abort

Subclause 18.5 describes the changes.

Header <csetjmp> (18.10.2): The following functions have different behavior:

- longjmp

Subclause 18.10.2 describes the changes.

### C.5.4.1 Macro offsetof(type, member-designator) [diff.offsetof]

The macro offsetof, defined in <cstddef> (18.2.1), accepts a restricted set of type arguments in this International Standard. Subclause 18.2.4 describes the change.

### C.5.4.2 Memory allocation functions [diff.malloc]

The functions aligned_alloc, calloc, malloc, and realloc are restricted in this International Standard. Subclause 20.10.11 describes the changes.
