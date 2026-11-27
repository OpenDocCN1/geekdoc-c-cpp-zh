# Table 29 — Hash requirements [hash]

| Expression | Return type | Requirement |
| :--- | :--- | :--- |
| h(k) | size_t | The value returned shall depend only on the argument k for the duration of the program. [Note: Thus all evaluations of the expression h(k) with the same value for k yield the same result for a given execution of the program. — end note] [Note: For two different values t1 and t2, the probability that h(t1) and h(t2) compare equal should be very small, approaching 1.0 / numeric_limits<size_t>::max(). — end note] |
| h(u) | size_t | Shall not modify u. |

of their difference, the type of the size of objects in this allocation model, as well as the memory allocation and deallocation primitives for it. All of the string types (Clause 21), containers (Clause 23) (except array), string buffers and string streams (Clause 27), and match_results (Clause 28) are parameterized in terms of allocators.

2 The class template allocator_traits (20.10.8) supplies a uniform interface to all allocator types. Table 30 describes the types manipulated through allocators. Table 31 describes the requirements on allocator types and thus on types used to instantiate allocator_traits. A requirement is optional if the last column of Table 31 specifies a default for a given expression. Within the standard library allocator_traits template, an optional requirement that is not supplied by an allocator is replaced by the specified default expression. A user specialization of allocator_traits may provide different defaults and may provide defaults for different requirements than the primary template. Within Tables 30 and 31, the use of move and forward always refers to std::move and std::forward, respectively.

# Table 30 — Descriptive variable definitions

| Variable | Definition |
| :--- | :--- |
| T, U, C | any cv-unqualified object type (3.9) |
| X | an Allocator class for type T |
| Y | the corresponding Allocator class for type U |
| XX | the type allocator_traits<X> |
| YY | the type allocator_traits<Y> |
| a, a1, a2 | lvalues of type X |
| u | the name of a variable being declared |
| b | a value of type Y |
| c | a pointer of type C* through which indirection is valid |
| p | a value of type XX::pointer, obtained by calling a1.allocate, where a1 == a |
| q | a value of type XX::const_pointer obtained by conversion from a value p. |
| w | a value of type XX::void_pointer obtained by conversion from a value p |
| x | a value of type XX::const_void_pointer obtained by conversion from a value q or a value w |