4 Unless otherwise specified, non-member functions in the standard library shall not use functions from another namespace which are found through argument-dependent name lookup (3.4.2). [Note: The phrase “unless otherwise specified” is intended to allow argument-dependent lookup in cases like that of ostream_iterator::operator= (24.6.2.2):

```
Effects:
*out_stream << value;
if (delim == 0)
*out_stream << delim;
return *this;
-- end note ]
```

# 17.5.5.5 Member functions

+   1 It is unspecified whether any member functions in the C++ standard library are defined as inline (7.12).
+   2 For a non-virtual member function described in the C++ standard library, an implementation may declare a different set of member function signatures, provided that any call to the member function that would select an overload from the set of declarations described in this International Standard behaves as if that overload were selected. [Note: For instance, an implementation may add parameters with default values, or replace a member function with default arguments with two or more member functions with equivalent behavior, or add additional signatures for a member function name. — end note]

# 17.5.5.6 Contexpr functions and constructors

+   1 This International Standard explicitly requires that certain standard library functions are constexpr (7.1.5). An implementation shall not declare any standard library function signature as constexpr except for those where it is explicitly required. Within any header that provides any non-defining declarations of constexpr functions or constructors an implementation shall provide corresponding definitions.

# 17.5.5.7 Requirements for stable algorithms

+   1 When the requirements for an algorithm state that it is “stable” without further elaboration, it means:
+   (1.1) — For the sort algorithms the relative order of equivalent elements is preserved.
+   (1.2) — For the remove and copy algorithms the relative order of the elements that are not removed is preserved.
+   (1.3) — For the merge algorithms, for equivalent elements in the original two ranges, the elements from the first range (preserving their original order) precede the elements from the second range (preserving their original order).

# 17.5.5.8 Reentrancy

+   1 Except where explicitly specified in this International Standard, it is implementation-defined which functions in the C++ standard library may be recursively reentered.

# 17.5.5.9 Data race avoidance

+   1 This section specifies requirements that implementations shall meet to prevent data races (1.10). Every standard library function shall meet each requirement unless otherwise specified. Implementations may prevent data races in cases other than those specified below.
+   2 A C++ standard library function shall not directly or indirectly access objects (1.10) accessible by threads other than the current thread unless the objects are accessed directly or indirectly via the function’s arguments, including this.
+   3 A C++ standard library function shall not directly or indirectly modify objects (1.10) accessible by threads other than the current thread unless the objects are accessed directly or indirectly via the function’s non-const arguments, including this.