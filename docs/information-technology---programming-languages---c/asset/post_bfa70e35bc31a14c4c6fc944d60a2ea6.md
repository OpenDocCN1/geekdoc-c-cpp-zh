
- e) that has a template type parameter named IntType is undefined unless the corresponding template argument is cv-unqualified and is one of short, int, long, long long, unsigned short, unsigned int, unsigned long, or unsigned long.

- f) that has a template type parameter named UIntType is undefined unless the corresponding template argument is cv-unqualified and is one of unsigned short, unsigned int, unsigned long, or unsigned long long.

2 Throughout this subclause 26.5, phrases of the form “x is an iterator of a specific kind” shall be interpreted as equivalent to the more formal requirement that “x is a value of a type satisfying the requirements of the specified iterator type.”

3 Throughout this subclause 26.5, any constructor that can be called with a single argument and that satisfies a requirement specified in this subclause shall be declared explicit.

## 26.5.1.2 Seed sequence requirements

1 A seed sequence is an object that consumes a sequence of integer-valued data and produces a requested number of unsigned integer values i, 0 <= i < 2^32, based on the consumed data. [Note: Such an object provides a mechanism to avoid replication of streams of random variates. This can be useful, for example, in applications requiring large numbers of random number engines. — end note]

2 Class S satisfies the requirements of a seed sequence if the expressions shown in Table 115 are valid and have the indicated semantics, and if S also satisfies all other requirements of this section 26.5.1.2. In that Table and throughout this section:

- a) T is the type named by S::associated result_type;
- b) q is a value of S and r is a possibly const value of S;
- c) ib and ie are input iterators with an unsigned integer value_type of at least 32 bits;
- d) rb and re are mutable random access iterators with an unsigned integer value_type of at least 32 bits; and
- e) ob is an output iterator; and
- f) il is a value of initializer_list<T>.

### Table 115 — Seed sequence requirements

| Expression | Return type | Pre/post-condition | Complexity |
|---|---|---|---|
| S::result_type | T | T is an unsigned integer type (3.9.1) of at least 32 bits. | compile-time |
| S() | | Creates a seed sequence with the same initial state as all other default-constructed seed sequences of type S. | constant |
| S(ib, ie) | | Creates a seed sequence having internal state that depends on some or all of the bits of the supplied sequence [ib, ie). | O(ie - ib) |
| S(il) | | Same as S(il.begin(), il.end()). | same as S(il.begin(), il.end()) |
| q.generate(rb, re) | void | Does nothing if rb == re. Otherwise, fills the supplied sequence [rb, re) with 32-bit quantities that depend on the sequence supplied to the constructor and possibly also depend on the history of generate's previous invocations. | O(re - rb) |
| r.size() | size_t | The number of 32-bit units that would be copied by a call to r.param. | constant |
| r.param(ob) | void | Copies to the given destination a sequence of 32-bit units that can be provided to the constructor of a second object of type S, and that would reproduce in that second object a state indistinguishable from the state of the first object. | O(r.size()) |

## 26.5.1.3 Uniform random number generator requirements

A uniform random number generator g of type G is a function object returning unsigned integer values such that each value in the range of possible results has (ideally) equal probability of being returned. [Note: The degree to which g's results approximate the ideal is often determined statistically. —end note]

A class G satisfies the requirements of a uniform random number generator if the expressions shown in Table 116 are valid and have the indicated semantics, and if G also satisfies all other requirements of this section 26.5.1.3. In that Table and throughout this section:

- a) T is the type named by G's associated result_type, and
- b) g is a value of G.

### Table 116 — Uniform random number generator requirements

| Expression | Return type | Pre/post-condition | Complexity |
|---|---|---|---|
| G::result_type | T | T is an unsigned integer type (3.9.1). | compile-time |
| g() | T | Returns a value in the closed interval [G::min(), G::max()]. | amortized constant |
| G::min() | T | Denotes the least value potentially returned by operator(). | compile-time |
| G::max() | T | Denotes the greatest value potentially returned by operator(). | compile-time |

The following relation shall hold: G::min() < G::max().

## 26.5.1.4 Random number engine requirements

- 1 A random number engine (commonly shortened to engine) e of type E is a uniform random number generator that additionally meets the requirements (e.g., for seeding and for input/output) specified in this section.

- 2 At any given time, e has a state e_i for some integer i >= 0. Upon construction, e has an initial state e_0. An engine's state may be established via a constructor, a seed function, assignment, or a suitable operator>>.

- 3 E's specification shall define:
- a) the size of E's state in multiples of the size of result_type, given as an integral constant expression;
- b) the transition algorithm TA by which e's state e_i is advanced to its successor state e_{i+1}; and
- c) the generation algorithm GA by which an engine's state is mapped to a value of type result_type.

- 4 A class E that satisfies the requirements of a uniform random number generator (26.5.1.3) also satisfies the requirements of a random number engine if the expressions shown in Table 117 are valid and have the indicated semantics, and if E also satisfies all other requirements of this section 26.5.1.4. In that Table and throughout this section:
- a) T is the type named by E's associated result_type;
- b) e is a value of E, v is an lvalue of E, x and y are (possibly const) values of E;
- c) s is a value of T;
- d) q is an lvalue satisfying the requirements of a seed sequence (26.5.1.2);
- e) z is a value of type unsigned long long;
- f) os is an lvalue of the type of some class template specialization basic_ostream<charT, traits>; and
- g) is is an lvalue of the type of some class template specialization basic_istream<charT, traits>;

where charT and traits are constrained according to Clause 21 and Clause 27.

### Table 117 — Random number engine requirements

| Expression | Return type | Pre/post-condition | Complexity |
|---|---|---|---|
| E() | | Creates an engine with the same initial state as all other default-constructed engines of type E. | O(size of state) |
| E(x) | | Creates an engine that compares equal to x. | O(size of state) |
| E(s) | | Creates an engine with initial state determined by s. | O(size of state) |
| E(q)^273 | | Creates an engine with an initial state that depends on a sequence produced by one call to q.generate. | same as complexity of q.generate called on a sequence whose length is size of state |
| e.seed() | void | post: e == E(). | same as E() |
| e.seed(s) | void | post: e == E(s). | same as E(s) |
| e.seed(q) | void | post: e == E(q). | same as E(q) |
| e() | T | Advances e's state e_i to e_{i+1} = TA(e_i) and returns GA(e_i). | per Table 116 |
| e.discard(z)^274 | void | Advances e's state e_i to e_{i+z} by any means equivalent to z consecutive calls e(). | no worse than the complexity of z consecutive calls e() |
| x == y | bool | This operator is an equivalence relation. With S_x and S_y as the infinite sequences of values that would be generated by repeated future calls to x() and y(), respectively, returns true if S_x == S_y; else returns false. | O(size of state) |
| x != y | bool | !(x == y). | O(size of state) |
| os << x | reference to the type of os | With os.fmtflags set to ios_base::dec \| ios_base::left and the fill character set to the space character, writes to os the textual representation of x's current state. In the output, adjacent numbers are separated by one or more space characters. post: The os.fmtflags and fill character are unchanged. | O(size of state) |

273) This constructor (as well as the subsequent corresponding seed() function) may be particularly useful to applications requiring a large number of independent random sequences.

274) This operation is common in user code, and can often be implemented in an engine-specific manner so as to provide significant performance improvements over an equivalent naive loop that makes z consecutive calls e().
