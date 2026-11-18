tution property or referential transparency.) Algorithms on input iterators should never attempt to pass through the same iterator twice. They should be single pass algorithms. Value type T is not required to be a CopyAssignable type (Table 23). These algorithms can be used with istreams as the source of the input data through the istream_iterator class template. — end note]

# 24.2.4 Output iterators

# [output.iterators]

+   1 A class or pointer type X satisfies the requirements of an output iterator if X satisfies the Iterator requirements (24.2.2) and the expressions in Table 108 are valid and have the indicated semantics.

Table 108 — Output iterator requirements (in addition to Iterator)

| Expression | Return type | Operational semantics | Assertion/note pre-/post-condition |
| :--- | :--- | :--- | :--- |
| `*r = o` | result is not used | | Remark: After this operation `r` is not required to be dereferenceable.
post: `r` is incrementable. |
| `++r` | `X&` | | `&r == ++r.` Remark: After this operation `r` is not required to be dereferenceable.
post: `r` is incrementable. |
| `r++` | convertible to `const X&` | `{ X tmp = r; ++r; return tmp; }` | Remark: After this operation `r` is not required to be dereferenceable.
post: `r` is incrementable. |
| `*r++ = o` | result is not used | | Remark: After this operation `r` is not required to be dereferenceable.
post: `r` is incrementable. |

+   2 [Note: The only valid use of an `operator*` is on the left side of the assignment statement. Assignment through the same value of the iterator happens only once. Algorithms on output iterators should never attempt to pass through the same iterator twice. They should be single pass algorithms. Equality and inequality might not be defined. Algorithms that take output iterators can be used with ostreams as the destination for placing data through the `ostream_iterator` class as well as with insert iterators and insert pointers. — end note]

# 24.2.5 Forward iterators

# [forward.iterators]

+   1 A class or pointer type X satisfies the requirements of a forward iterator if if

+   — X satisfies the requirements of an input iterator (24.2.3),

+   — X satisfies the DefaultConstructible requirements (17.6.3.1),

+   — if X is a mutable iterator, `reference` is a reference to T; if X is a const iterator, `reference` is a reference to const T,

+   — the expressions in Table 109 are valid and have the indicated semantics, and

+   — objects of type X offer the multi-pass guarantee, described below.

§ 24.2.5