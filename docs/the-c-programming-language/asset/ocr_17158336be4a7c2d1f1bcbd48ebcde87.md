[4]  **const** (§7.5, §7.5); partially added to C
[5]  The Boolean type **bool** (§6.2.2); partially added to C99
[6]  Named casts (§11.5.2)

+   Facilities for user-defined types:
+   [1]  Classes (Chapter 16)
+   [2]  Member functions (§16.2.1) and member classes (§16.2.13)
+   [3]  Constructors and destructors (§16.2.5, Chapter 17)
+   [4]  Derived classes (Chapter 20, Chapter 21)
+   [5]  **virtual** functions and abstract classes (§20.3.2, §20.4)
+   [6]  Public/protected/private access control (§16.2.3, §20.5)
+   [7]  **friends** (§19.4)
+   [8]  Pointers to members (§20.6)
+   [9]  **static** members (§16.2.12)
+   [10] **mutable** members (§16.2.9.3)
+   [11] Operator overloading (Chapter 18)
+   [12] References (§7.7)

+   Features primarily for program organization (in addition to classes):
+   [1]  Templates (Chapter 23)
+   [2]  Inline functions (§12.1.3); added to C99
+   [3]  Default arguments (§12.2.5)
+   [4]  Function overloading (§12.5)
+   [5]  Namespaces (§14.3.1)
+   [6]  Explicit scope qualification (operator `::` §6.3.4)
+   [7]  Exceptions (§2.4.3.1, Chapter 13)
+   [8]  Run-Time Type Identification (Chapter 22)
+   [9]  Generalized constant expressions (**constexpr**; §2.2.3, §10.4, §12.1.6)

The C++11 features listed in §44.2 are not in C.

The keywords added by C++ (§44.3.1) can be used to spot most C++-specific facilities. However, some facilities, such as function overloading and **consts** in constant expressions, are not identified by a keyword.

C++’s linking for functions is type-safe, whereas C’s rules do not require type safety when linking functions. This implies that on some (most?) implementations, a C++ function must be declared **extern "C"** to be compiled as C++ and also conform to C calling conventions (§15.2.5). For example:

```
```cpp
double sin(double);            // may not link to C code
extern "C" double cos(double); // will link to C code
```
```

The **_cplusplus** macro can be used to determine whether a program is being processed by a C or a C++ compiler (§15.2.5).

In addition to the features listed, the C++ library (§30.1.1, §30.2) is mostly C++-specific. The C standard library offers type-generic macros in <**tgmath.h**> and **Complex** number support in <**complex.h**, approximating <**complex**>.

C also offers <**stdbool.h**, offering **Bool** and the alias **bool** to approximate C++’s **bool**.