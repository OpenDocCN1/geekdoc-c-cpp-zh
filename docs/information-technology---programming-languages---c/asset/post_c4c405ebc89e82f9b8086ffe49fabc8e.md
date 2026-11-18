

| Subclause | Header(s) |
| --- | --- |
| 18.2 Types | <ciso646> |
| 18.3 Implementation properties | <cfloat> <limits> <climits> |
| 18.4 Integer types | <cstdint> |
| 18.5 Start and termination | <cstdlib> |
| 18.6 Dynamic memory management | <new> |
| 18.7 Type identification | <typeinfo> |
| 18.8 Exception handling | <exception> |
| 18.9 Initializer lists | <initializer_list> |
| 18.10 Other runtime support | <cstdalign> <cstdarg> <cstdbool> |
| 20.9 Type traits | <type_traits> |
| 29 Atomics | <atomic> |

atexit, exit, and quick_exit (18.5). The other headers listed in this table shall meet the same requirements as for a hosted implementation.

## 17.6.2 Using the library [using]

### 17.6.2.1 Overview [using.overview]

- 1 This section describes how a C++ program gains access to the facilities of the C++ standard library. 17.6.2.2 describes effects during translation phase 4, while 17.6.2.3 describes effects during phase 8 (2.2).

### 17.6.2.2 Headers [using.headers]

- 1 The entities in the C++ standard library are defined in headers, whose contents are made available to a translation unit when it contains the appropriate #include preprocessing directive (16.2).

- 2 A translation unit may include library headers in any order (Clause 2). Each may be included more than once, with no effect different from being included exactly once, except that the effect of including either <cassert> or <assert.h> depends each time on the lexically current definition of NDEBUG.178

- 3 A translation unit shall include a header only outside of any external declaration or definition, and shall include the header lexically before the first reference in that translation unit to any of the entities declared in that header.

### 17.6.2.3 Linkage [using.linkage]

- 1 Entities in the C++ standard library have external linkage (3.5). Unless otherwise specified, objects and functions have the default extern "C++" linkage (7.5).

- 2 Whether a name from the C standard library declared with external linkage has extern "C" or extern "C++" linkage is implementation-defined. It is recommended that an implementation use extern "C++" linkage for this purpose.179

178) This is the same as the Standard C library.
179) The only reliable way to declare an object or function signature from the Standard C library is by including the header that declares it, notwithstanding the latitude granted in 7.1.7 of the C Standard.

- 3 Objects and functions defined in the library and required by a C++ program are included in the program prior to program startup.
SEE ALSO: replacement functions (17.6.4.6), run-time changes (17.6.4.7).

## 17.6.3 Requirements on types and expressions [utility.requirements]

1 17.6.3.1 describes requirements on types and expressions used to instantiate templates defined in the C++ standard library. 17.6.3.2 describes the requirements on swappable types and swappable expressions. 17.6.3.3 describes the requirements on pointer-like types that support null values. 17.6.3.4 describes the requirements on hash function objects. 17.6.3.5 describes the requirements on storage allocators.

### 17.6.3.1 Template argument requirements [utility.arg.requirements]

1 The template definitions in the C++ standard library refer to various named requirements whose details are set out in tables 17–24. In these tables, T is an object or reference type to be supplied by a C++ program instantiating a template; a, b, and c are values of type (possibly const) T; s and t are modifiable values of type T; u denotes an identifier; rv is an rvalue of type T; and v is an lvalue of type (possibly const) T or an rvalue of type const T.

2 In general, a default constructor is not required. Certain container class member function signatures specify T() as a default argument. T() shall be a well-defined expression (8.5) if one of those signatures is called using the default argument (8.3.6).

Table 17 — EqualityComparable requirements [equalitycomparable]

| Expression | Return type | Requirement |
| :--- | :--- | :--- |
| a == b | convertible to bool | == is an equivalence relation, that is, it has the following properties: — For all a, a == a. — If a == b, then b == a. — If a == b and b == c, then a == c. |

Table 18 — LessThanComparable requirements [lessthancomparable]

| Expression | Return type | Requirement |
| :--- | :--- | :--- |
| a < b | convertible to bool | < is a strict weak ordering relation (25.4) |

Table 19 — DefaultConstructible requirements [defaultconstructible]

| Expression | Post-condition |
| :--- | :--- |
| T t; | object t is default-initialized |
| T u{}; | object u is value-initialized |
| T() T{} | a temporary object of type T is value-initialized |

Table 20 — MoveConstructible requirements [moveconstructible]

| Expression | Post-condition |
| :--- | :--- |
| T u = rv; | u is equivalent to the value of rv before the construction |
| T(rv) | T(rv) is equivalent to the value of rv before the construction<br>rv's state is unspecified [Note: rv must still meet the requirements of the library component that is using it. The operations listed in those requirements must work as specified whether rv has been moved from or not. — end note] |

Table 21 — CopyConstructible requirements (in addition to MoveConstructible) [copyconstructible]

| Expression | Post-condition |
| :--- | :--- |
| T u = v; | the value of v is unchanged and is equivalent to u |
| T(v) | the value of v is unchanged and is equivalent to T(v) |

Table 22 — MoveAssignable requirements [moveassignable]

| Expression | Return type | Return value | Post-condition |
| :--- | :--- | :--- | :--- |
| t = rv | T& | t | t is equivalent to the value of rv before the assignment<br>rv's state is unspecified. [Note: rv must still meet the requirements of the library component that is using it. The operations listed in those requirements must work as specified whether rv has been moved from or not. — end note] |

Table 23 — CopyAssignable requirements (in addition to MoveAssignable) [copyassignable]

| Expression | Return type | Return value | Post-condition |
| :--- | :--- | :--- | :--- |
| t = v | T& | t | t is equivalent to v, the value of v is unchanged |

Table 24 — Destructible requirements [destructible]

| Expression | Post-condition |
| :--- | :--- |
| u.~T() | All resources owned by u are reclaimed, no exception is propagated. |

### 17.6.3.2 Swappable requirements [swappable.requirements]

1 This subclause provides definitions for swappable types and expressions. In these definitions, let t denote an expression of type T, and let u denote an expression of type U.

- 2 An object t is swappable with an object u if and only if:
  - the expressions swap(t, u) and swap(u, t) are valid when evaluated in the context described below, and
  - these expressions have the following effects:
    - the object referred to by t has the value originally held by u and
    - the object referred to by u has the value originally held by t.

3 The context in which swap(t, u) and swap(u, t) are evaluated shall ensure that a binary non-member function named “swap” is selected via overload resolution (13.3) on a candidate set that includes:

- the two swap function templates defined in <utility> (20.2) and
- the lookup set produced by argument-dependent lookup (3.4.2).

[Note: If T and U are both fundamental types or arrays of fundamental types and the declarations from the header <utility> are in scope, the overall lookup set described above is equivalent to that of the qualified name lookup applied to the expression std::swap(t, u) or std::swap(u, t) as appropriate. — end note]

[Note: It is unspecified whether a library component that has a swappable requirement includes the header <utility> to ensure an appropriate evaluation context. — end note]

- 4 An rvalue or lvalue t is swappable if and only if t is swappable with any rvalue or lvalue, respectively, of type T.

- 5 A type X satisfying any of the iterator requirements (24.2) is ValueSwappable if, for any dereferenceable object x of type X, *x is swappable.

[Example: User code can ensure that the evaluation of swap calls is performed in an appropriate context under the various conditions as follows:]

```
#include <utility>

// Requires: std::forward<T>(t) shall be swappable with std::forward<U>(u).
// template <class T, class U>
void value_swap(T& t, U& u) {
    using std::swap;
    swap(std::forward<T>(t), std::forward<U>(u)); // OK: uses "swappable with" conditions
    // for rvalues and lvalues
}

// Requires: lvalues of T shall be swappable.
// template <class T>
void lv_swap(T& t1, T& t2) {
    using std::swap;
    swap(t1, t2); // OK: uses swappable conditions for
    // lvalues of type T
}

namespace N {
    struct A { int m; };
    struct Proxy { A &a; };
    Proxy proxy(A &a) { return Proxy{ &a }; }

    void swap(A& x, Proxy p) {
        std::swap(x.m, p.a->m); // OK: uses context equivalent to swappable
        // conditions for fundamental types
    }

    void swap(Proxy p, A& x) { swap(x, p); } // satisfy symmetry constraint
}

int main() {
    int i = 1, j = 2;
    lv_swap(i, j);
    assert(i == 2 && j == 1);

    N::A a1 = { 5 }, a2 = { -5 };
    value_swap(a1, proxy(a2));
    assert(a1.m == -5 && a2.m == 5);
}
```

