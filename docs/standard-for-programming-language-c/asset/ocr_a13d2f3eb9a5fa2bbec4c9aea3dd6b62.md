[ Note: A container calls allocator_traits<A>::construct(m, p, args) to construct an element at p using args, with m == get_allocator(). The default construct in allocator will call :new((void*)p) T(args), but specialized allocators may choose a different definition. — end note ]

16 In Table 86, X denotes an allocator-aware container class with a value_type of T using allocator of type A, u denotes a variable, a and b denote non-const lvalues of type X, t denotes an lvalue or a const rvalue of type X, rv denotes a non-const rvalue of type X, and m is a value of type A.

# Table 86 — Allocator-aware container requirements

| Expression | Return type | Assertion/note pre-/post-condition | Complexity |
| :--- | :--- | :--- | :--- |
| allocator_type | A | Requires: allocator_type::value_type is the same as X::value_type. | compile time |
| get_allocator() | A | | constant |
| X(); X u; | | DefaultConstructible. Postconditions: u.empty() returns true, u.get_allocator() == A() | constant |
| X(m) X u(m); | | Postconditions: u.empty() returns true, u.get_allocator() == m | constant |
| X(t, m) X u(t, m); | | Requires: T is CopyInsertable into X. Postconditions: u == t, u.get_allocator() == m | linear |
| X(rv) X u(rv); | | Postconditions: u shall have the same elements as rv had before this construction; the value of u.get_allocator() shall be the same as the value of rv.get_allocator() before this construction. | constant |
| X(rv, m) X u(rv, m); | | Requires: T is MoveInsertable into X. Postconditions: u shall have the same elements, or copies of the elements, that rv had before this construction, u.get_allocator() == m | constant if m == rv.get_allocator(), otherwise linear |
| a = t | X& | Requires: T is CopyInsertable into X and CopyAssignable. Postconditions: a == t | linear |