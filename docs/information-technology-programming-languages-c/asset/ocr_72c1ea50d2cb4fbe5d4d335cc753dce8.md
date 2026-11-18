```
assert(a1.n == -5 && a2.n == 5);
}
— end example —
```

# ## 20.5.3.3 NullablePointer requirements

+   1. A NullablePointer type is a pointer-like type that supports null values. A type P meets the requirements of NullablePointer if:
+      (1.1) — P satisfies the requirements of EqualityComparable, DefaultConstructible, CopyConstructible, CopyAssignable, and Destructible,
+      (1.2) — lvalues of type P are swappable (20.5.3.2),
+      (1.3) — the expressions shown in Table 28 are valid and have the indicated semantics, and
+      (1.4) — P satisfies all the other requirements of this subclause.
+   2. A value-initialized object of type P produces the null value of the type. The null value shall be equivalent only to itself. A default-initialized object of type P may have an indeterminate value. [Note: Operations involving indeterminate values may cause undefined behavior. — end note]
+   3. An object p of type P can be contextually converted to bool (Clause 7). The effect shall be as if p != nullptr had been evaluated in place of p.
+   4. No operation which is part of the NullablePointer requirements shall exit via an exception.
+   5. In Table 28, u denotes an identifier, t denotes a non-const lvalue of type P, a and b denote values of type (possibly const) P, and np denotes a value of type (possibly const) std::nullptr_t.

| Expression | Return type | Operational semantics |
| :--- | :--- | :--- |
| P u(np);
P u = np; | | Postconditions: u == nullptr |
| P(np) | | Postconditions: P(np) == nullptr |
| t = np | P& | Postconditions: t == nullptr |
| a != b
a ! = b | contextually convertible to bool | !(a == b) |
| a == np
np == a | contextually convertible to bool | a == P() |
| a != np
np != a | contextually convertible to bool | !(a == np) |

# ## 20.5.3.4 Hash requirements

+   1. A type H meets the Hash requirements if:
+      (1.1) — it is a function object type (23.14),
+      (1.2) — it satisfies the requirements of CopyConstructible and Destructible (20.5.3.1), and
+      (1.3) — the expressions shown in Table 29 are valid and have the indicated semantics.
+   2. Given Key is an argument type for function objects of type H, in Table 29 h is a value of type H, u is an lvalue of type Key, and k is a value of a type convertible to (possibly const) Key.

# ## 20.5.3.5 Allocator requirements

1. The library describes a standard set of requirements for allocators, which are class-type objects that encapsulate the information about an allocation model. This information includes the knowledge of pointer types, the type