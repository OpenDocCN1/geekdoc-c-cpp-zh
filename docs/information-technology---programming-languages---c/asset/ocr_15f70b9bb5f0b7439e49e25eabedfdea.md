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

exit, exit, and quick_exit (18.5). The other headers listed in this table shall meet the same requirements as for a hosted implementation.

# 17.6.2 Using the library [using]

# 17.6.2.1 Overview [using.overview]

+   1 This section describes how a C++ program gains access to the facilities of the C++ standard library. 17.6.2.2 describes effects during translation phase 4, while 17.6.2.3 describes effects during phase 8 (2.2).

# 17.6.2.2 Headers [using.headers]

+   1 The entities in the C++ standard library are defined in headers, whose contents are made available to a translation unit when it contains the appropriate #include preprocessing directive (16.2).

+   2 A translation unit may include library headers in any order (Clause 2). Each may be included more than once, with no effect different from being included exactly once, except that the effect of including either <cassert> or <assert.h> depends each time on the lexically current definition of NDEBUG.178

+   3 A translation unit shall include a header only outside of any external declaration or definition, and shall include the header lexically before the first reference in that translation unit to any of the entities declared in that header.

# 17.6.2.3 Linkage [using.linkage]

+   1 Entities in the C++ standard library have external linkage (3.5). Unless otherwise specified, objects and functions have the default extern "C++" linkage (7.5).

+   2 Whether a name from the C standard library declared with external linkage has extern "C" or extern "C++" linkage is implementation-defined. It is recommended that an implementation use extern "C++" linkage for this purpose.179

178) This is the same as the Standard C library.
179) The only reliable way to declare an object or function signature from the Standard C library is by including the header that declares it, notwithstanding the latitude granted in 7.1.7 of the C Standard.