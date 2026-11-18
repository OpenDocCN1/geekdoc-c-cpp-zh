
| Expression | Return type | Pre/post-condition | Complexity |
| :--- | :--- | :--- | :--- |
| `is >> v` | reference to the type of `is` | With `is.fmtflags` set to `ios_base::dec`, sets `v`'s state as determined by reading its textual representation from `is`. If bad input is encountered, ensures that `v`'s state is unchanged by the operation and calls `is.setstate(ios::failbit)` (which may throw `ios::failure` (30.5.5.4)). If a textual representation written via `os << x` was subsequently read via `is >> v`, then `x == v` provided that there have been no intervening invocations of `x` or of `v`. Requires: `is` provides a textual representation that was previously written using an output stream whose imbued locale was the same as that of `is`, and whose type's template specialization arguments `charT` and `traits` were respectively the same as those of `is`. Postconditions: The `is.fmtflags` are unchanged. | O(size of state) |

- 5 E shall meet the requirements of `CopyConstructible` (Table 24) and `CopyAssignable` (Table 26) types. These operations shall each be of complexity no worse than O(size of state).

## 29.6.1.5 Random number engine adaptor requirements [rand.req.adapt]

- 1 A random number engine adaptor (commonly shortened to adaptor) a of type A is a random number engine that takes values produced by some other random number engine, and applies an algorithm to those values in order to deliver a sequence of values with different randomness properties. An engine b of type B adapted in this way is termed a base engine in this context. The expression `a.base()` shall be valid and shall return a const reference to a's base engine.

- 2 The requirements of a random number engine type shall be interpreted as follows with respect to a random number engine adaptor type.

```
A : A();
```

- 3 Effects: The base engine is initialized as if by its default constructor.

```
bool operator==(const A& a1, const A& a2);
```

- 4 Returns: true if a1's base engine is equal to a2's base engine. Otherwise returns false.

```
A::A(result_type s);
```

- 5 Effects: The base engine is initialized with s.

```
template<class Seq> A::A(Seq& q);
```

- 6 Effects: The base engine is initialized with q.

```
void seed();
```

- 7 Effects: With b as the base engine, invokes b.seed().

```
void seed(result_type s);
```

- 8 Effects: With b as the base engine, invokes b.seed(s).

```
template<class Seq> void seed(Seq& q);
```

- 9 Effects: With b as the base engine, invokes b.seed(q).

- 10 A shall also satisfy the following additional requirements:
  - a) The complexity of each function shall not exceed the complexity of the corresponding function applied to the base engine.
  - b) The state of A shall include the state of its base engine. The size of A's state shall be no less than the size of the base engine.
  - c) Copying A's state (e.g., during copy construction or copy assignment) shall include copying the state of the base engine of A.
  - d) The textual representation of A shall include the textual representation of its base engine.

## 29.6.1.6 Random number distribution requirements [rand.req.dist]

- 1 A random number distribution (commonly shortened to distribution) d of type D is a function object returning values that are distributed according to an associated mathematical probability density function p(z) or according to an associated discrete probability function P(z_i). A distribution's specification identifies its associated probability function p(z) or P(z_i).

- 2 An associated probability function is typically expressed using certain externally-supplied quantities known as the parameters of the distribution. Such distribution parameters are identified in this context by writing, for example, p(z | a, b) or P(z_i | a, b), to name specific parameters, or by writing, for example, p(z | {p}) or P(z_i | {p}), to denote a distribution's parameters p taken as a whole.

- 3 Class D satisfies the requirements of a random number distribution if the expressions shown in Table 105 are valid and have the indicated semantics, and if D and its associated types also satisfy all other requirements of this section 29.6.1.6. In that Table and throughout this section,
  a) T is the type named by D's associated result_type;
  b) P is the type named by D's associated param_type;
  c) d is a value of D, and x and y are (possibly const) values of D;
  d) glb and lub are values of T respectively corresponding to the greatest lower bound and the least upper bound on the values potentially returned by d's operator(), as determined by the current values of d's parameters;
  e) p is a (possibly const) value of P;
  f) g, g1, and g2 are lvalues of a type satisfying the requirements of a uniform random bit generator [29.6.1.3];
  g) os is an value of the type of some class template specialization basic_ostream<charT, traits>; and
  h) is is an value of the type of some class template specialization basic_istream<charT, traits>;
  where charT and traits are constrained according to Clauses 24 and 30.

## Table 105 — Random number distribution requirements

| Expression | Return type | Pre/post-condition | Complexity |
| :--- | :--- | :--- | :--- |
| D::result_type | T | T is an arithmetic type (6.9.1). | compile-time |
| D::param_type | P | | compile-time |
| D() | | Creates a distribution whose behavior is indistinguishable from that of any other newly default-constructed distribution of type D. | constant |
| D(p) | | Creates a distribution whose behavior is indistinguishable from that of a distribution newly constructed directly from the values used to construct p. | same as p's construction |
| d.reset() | void | Subsequent uses of d do not depend on values produced by any engine prior to invoking reset. | constant |
| x.param() | P | Returns a value p such that D(p).param() == p. | no worse than the complexity of D(p) |
| d.param(p) | void | Postconditions: d.param() == p. | no worse than the complexity of D(p) |
| d(g) | T | With p = d.param(), the sequence of numbers returned by successive invocations with the same object g is randomly distributed according to the associated p(x| {p}) or P(zi | {p}) function. | amortized constant number of invocations of g |
| d(g,p) | T | The sequence of numbers returned by successive invocations with the same objects g and p is randomly distributed according to the associated p(x| {p}) or P(zi | {p}) function. | amortized constant number of invocations of g |
| x.min() | T | Returns glb. | constant |
| x.max() | T | Returns lub. | constant |
| `x == y` | `bool` | This operator is an equivalence relation. Returns true if `x.param() == y.param()` and `S1 = S2`, where `S1` and `S2` are the infinite sequences of values that would be generated, respectively, by repeated future calls to `x(g1)` and `y(g2)` whenever `g1 == g2`. Otherwise returns false. | `constant` |
| `x != y` | `bool` | `!(x == y).` | `same as x == y.` |
| `os << x` | reference to the type of `os` | Writes to os a textual representation for the parameters and the additional internal data of x. Postconditions: The os.fmtflags and fill character are unchanged. | |
| `is >> d` | reference to the type of `is` | Restores from the is parameters and additional internal data of the value d. If bad input is encountered, ensures that d is unchanged by the operation and calls `is.setstate(ios::failbit)` (which may throw `ios::failure (30.5.5.4)`). Requires: is provides a textual representation that was previously written using an os whose imbued locale and whose type's template specialization arguments charT and traits were the same as those of is. Postconditions: The is.fmtflags are unchanged. | |

- 4. D shall satisfy the requirements of CopyConstructible (Table 24) and CopyAssignable (Table 26) types.

- 5. The sequence of numbers produced by repeated invocations of d(g) shall be independent of any invocation of os << d or of any const member function of D between any of the invocations d(g).

- 6. If a textual representation is written using os << x and that representation is restored into the same or a different object y of the same type using is >> y, repeated invocations of y(g) shall produce the same sequence of numbers as would repeated invocations of x(g).

- 7. It is unspecified whether D::param_type is declared as a (nested) class or via a typedef. In this subclause 29.6, declarations of D::param_type are in the form of typedefs for convenience of exposition only.

- 8. P shall satisfy the requirements of CopyConstructible (Table 24), CopyAssignable (Table 26), and EqualityComparable (Table 20) types.

- 9. For each of the constructors of D taking arguments corresponding to parameters of the distribution, P shall
