(2.1) — X satisfies the CopyConstructible, CopyAssignable, and Destructible requirements (20.5.3.1) and lvalues of type X are swappable (20.5.3.2), and

(2.2) — the expressions in Table 94 are valid and have the indicated semantics.

# Table 94 — Iterator requirements

| Expression | Return type | Operational semantics | Assertion/note pre-/post-condition |
|---|---|---|---|
| `*r` | unspecified | | `Requires: r is dereferenceable.` |
| `++r` | `X&` | | |

# 27.2.3 Input iterators

[input.iterators]

1 A class or pointer type X satisfies the requirements of an input iterator for the value type T if X satisfies the Iterator (27.2.2) and EqualityComparable (Table 20) requirements and the expressions in Table 95 are valid and have the indicated semantics.

2 In Table 95, the term domain of == is used in the ordinary mathematical sense to denote the set of values over which == is (required to be) defined. This set can change over time. Each algorithm places additional requirements on the domain of == for the iterator values it uses. These requirements can be inferred from the uses that algorithm makes of == and !=. [ Example: The call find(a,b,x) is defined only if the value of a has the property p defined as follows: b has property p and a value i has property p if (*i==x) or if (*i!=x and *++i has property p). — end example ]

# Table 95 — Input iterator requirements (in addition to Iterator)

| Expression | Return type | Operational semantics | Assertion/note pre-/post-condition |
|---|---|---|---|
| `a != b` | contextually convertible to bool | `!(a == b)` | `Requires: (a, b) is in the domain of ==.` |
| `*a` | reference, convertible to T | | `Requires: a is dereferenceable. The expression (void)*a, *a is equivalent to a. If a == b and (a, b) is in the domain of == then *a is equivalent to *b.` |
| `a->m` | `(*a).m` | | `Requires: a is dereferenceable.` |