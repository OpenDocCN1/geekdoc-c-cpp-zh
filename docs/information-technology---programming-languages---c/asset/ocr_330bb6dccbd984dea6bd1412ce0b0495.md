2 The domain of == for forward iterators is that of iterators over the same underlying sequence.

3 Two dereferenceable iterators a and b of type X offer the multi-pass guarantee if:

+   - a == b implies +a == +b and

+   - X is a pointer type or the expression (void)++X(a), *a is equivalent to the expression *a.

> [Note: The requirement that a == b implies +a == +b (which is not true for input and output iterators) and the removal of the restrictions on the number of the assignments through a mutable iterator (which applies to output iterators) allows the use of multi-pass one-directional algorithms with forward iterators. —end note]

# Table 109 — Forward iterator requirements (in addition to input iterator)

| Expression | Return type | Operational semantics | Assertion/note pre-/post-condition |
|---|---|---|---|
| r++ | convertible to const X& | { X tmp = r; ++r; return tmp; } | |
| *r++ | reference | | |

5 If a and b are equal, then either a and b are both dereferenceable or else neither is dereferenceable.

6 If a and b are both dereferenceable, then a == b if and only if *a and *b are bound to the same object.

# 24.2.6 Bidirectional iterators [bidirectional.iterators]

1 A class or pointer type X satisfies the requirements of a bidirectional iterator if, in addition to satisfying the requirements for forward iterators, the following expressions are valid as shown in Table 110.

# Table 110 — Bidirectional iterator requirements (in addition to forward iterator)

| Expression | Return type | Operational semantics | Assertion/note pre-/post-condition |
|---|---|---|---|
| --r | X& | | pre: there exists s such that r == ++s. post: r is dereferenceable. --(++r) == r. --r == --s implies r == s. &r == &--r. |
| r-- | convertible to const X& | { X tmp = r; --r; return tmp; } | |
| *r-- | reference | | |