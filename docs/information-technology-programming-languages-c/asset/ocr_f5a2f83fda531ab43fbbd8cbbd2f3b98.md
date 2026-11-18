# Table 19 — C++ headers for freestanding implementations

| Subclause | Header(s) |
| :--- | :--- |
| 21.2 Types | <ciso646> |
| 21.3 Implementation properties | <cfloat> <limits> <climits> |
| 21.4 Integer types | <cstdint> |
| 21.5 Start and termination | <cstdlib> |
| 21.6 Dynamic memory management | <new> |
| 21.7 Type identification | <typeinfo> |
| 21.8 Exception handling | <exception> |
| 21.9 Initializer lists | <initializer_list> |
| 21.10 Other runtime support | <cstdarg> |
| 21.15 Type traits | <type_traits> |
| 32 Atomics | <atomic> |
| D.4.2, D.4.3 Deprecated headers | <ctdalalign> <cstdbool> |

# 20.5.2 Using the library

# 20.5.2.1 Overview

This section describes how a C++ program gains access to the facilities of the C++ standard library. 20.5.2 describes effects during translation phase 4, while 20.5.2.3 describes effects during phase 8 (5.2).

# 20.5.2.2 Headers

+   1. The entities in the C++ standard library are defined in headers, whose contents are made available to a translation unit when it contains the appropriate #include preprocessing directive (19.2).
+   
+   2. A translation unit may include library headers in any order (Clause 5). Each may be included more than once, with no effect different from being included exactly once, except that the effect of including either <cassert> or <assert.h> depends each time on the lexically current definition of NDEBUG.173
+   
+   3. A translation unit shall include a header only outside of any declaration or definition, and shall include the header lexically before the first reference in that translation unit to any of the entities declared in that header. No diagnostic is required.

# 20.5.2.3 Linkage

+   1. Entities in the C++ standard library have external linkage (6.5). Unless otherwise specified, objects and functions have the default extern "C++" linkage (10.5).
+   
+   2. Whether a name from the C standard library declared with external linkage has extern "C" or extern "C++" linkage is implementation-defined. It is recommended that an implementation use extern "C++" linkage for this purpose.174
+   
+   3. Objects and functions defined in the library and required by a C++ program are included in the program prior to program startup.
+   
+   4. See also replacement functions (20.5.4.6), runtime changes (20.5.4.7).

173) This is the same as the C standard library.

174) The only reliable way to declare an object or function signature from the C standard library is by including the header that declares it, notwithstanding the latitude granted in 7.1.4 of the C Standard.