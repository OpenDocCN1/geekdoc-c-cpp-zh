f) that has a template type parameter named UIntType is undefined unless the corresponding template argument is cv-unqualified and is one of unsigned short, unsigned int, unsigned long, or unsigned long long.

2 Throughout this subclause 29.6, phrases of the form “x is an iterator of a specific kind” shall be interpreted as equivalent to the more formal requirement that “x is a value of a type satisfying the requirements of the specified iterator type”.

3 Throughout this subclause 29.6, any constructor that can be called with a single argument and that satisfies a requirement specified in this subclause shall be declared explicit.

# 29.6.1.2 Seed sequence requirements [rand.req.seedseq]

1 A seed sequence is an object that consumes a sequence of integer-valued data and produces a requested number of unsigned integer values i, 0 <= i < 2^32, based on the consumed data. [Note: Such an object provides a mechanism to avoid replication of streams of random variates. This can be useful, for example, in applications requiring large numbers of random number engines. — end note]

2 Class S satisfies the requirements of a seed sequence if the expressions shown in Table 102 are valid and have the indicated semantics, and if S also satisfies all other requirements of this section 29.6.1.2. In that Table and throughout this section:

+   a) T is the type named by S’s associated result_type;
+   b) q is a value of S and r is a possibly const value of S;
+   c) ib and ie are input iterators with an unsigned integer value_type of at least 32 bits;
+   d) rb and re are mutable random access iterators with an unsigned integer value_type of at least 32 bits;
+   e) ob is an output iterator; and
+   f) il is a value of initializer_list<T>.

# Table 102 — Seed sequence requirements

| Expression | Return type | Pre/post-condition | Complexity |
|---|---|---|---|
| S::result_type | T | T is an unsigned integer type (6.9.1) of at least 32 bits. | compile-time |
| S() | | Creates a seed sequence with the same initial state as all other default-constructed seed sequences of type S. | constant |
| S(ib,ie) | | Creates a seed sequence having internal state that depends on some or all of the bits of the supplied sequence [ib,ie). | O(ie - ib) |
| S(il) | | Same as S(il.begin(), il.end()). | same as S(il.begin(), il.end()) |