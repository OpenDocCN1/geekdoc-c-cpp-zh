# Table 14 — C++ library headers

| <algorithm> | <stream> | <list> | <regex> | <typeindex> |
| <array> | <functional> | <locale> | <set> | <typeinfo> |
| <atomic> | <future> | <map> | <sstream> | <type_traits> |
| <bitset> | <initializer_list> | <memory> | <stack> | <unordered_map> |
| <chrono> | <iostream> | <mutex> | <stdexcept> | <unordered_set> |
| <codecvt> | <ios> | <new> | <streambuf> | <utility> |
| <complex> | <iosfwd> | <numeric> | <string> | <valarray> |
| <condition_variable> | <iostream> | <ostream> | <strstream> | <vector> |
| <deque> | <istream> | <queue> | <system_error> | |
| <exception> | <iterator> | <random> | <thread> | |
| <forward_list> | <limits> | <ratio> | <tuple> | |

# Table 15 — C++ headers for C library facilities

| <cassert> | <cinttypes> | <csignal> | <cstdint> | <cwchar> |
| <ccomplex> | <ciso646> | <cstdalign> | <cstdbool> | <cwctype> |
| <ctype> | <climits> | <cstdarg> | <cstring> | |
| <cerrno> | <clocale> | <cstdbool> | <ctgmath> | |
| <cenv> | <cmath> | <cstdio> | <ctime> | |
| <cfloat> | <csetjmp> | <cstdint> | <cuchar> | |

TR, as appropriate, as if by inclusion. In the C++ standard library, however, the declarations (except for names which are defined as macros in C) are within namespace scope (3.3.6) of the namespace std. It is unspecified whether these names are first declared within the global namespace scope and are then injected into namespace std by explicit using-declarations (7.3.3).

+   5 Names which are defined as macros in C shall be defined as macros in the C++ standard library, even if C grants license for implementation as functions. [Note: The names defined as macros in C include the following: assert, offsetof, setjmp, va_arg, va_end, and va_start. — end note]

+   6 Names that are defined as functions in C shall be defined as functions in the C++ standard library.175

+   7 Identifiers that are keywords or operators in C++ shall not be defined as macros in C++ standard library headers.176

+   8 D.5, C standard library headers, describes the effects of using the name.h (C header) form in a C++ program.177

# 17.6.1.3 Freestanding implementations

> [compliance]

+   1 Two kinds of implementations are defined: hosted and freestanding (1.4). For a hosted implementation, this International Standard describes the set of available headers.

+   2 A freestanding implementation has an implementation-defined set of headers. This set shall include at least the headers shown in Table 16.

+   3 The supplied version of the header <cstdint> shall declare at least the functions abort, atexit, at_quick_

(175) This disallows the practice, allowed in C, of providing a masking macro in addition to the function prototype. The only way to achieve equivalent inline behavior in C++ is to provide a definition as an extern inline function.

(176) In particular, including the standard header <iso646.h> or <ciso646> has no effect.

(177) The ".h" headers dump all their names into the global namespace, whereas the newer forms keep their names in namespace std. Therefore, the newer forms are the preferred forms for all uses except for C++ programs which are intended to be strictly compatible with C.