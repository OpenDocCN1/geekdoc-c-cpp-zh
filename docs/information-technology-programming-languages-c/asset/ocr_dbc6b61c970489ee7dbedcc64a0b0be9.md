```
template<class Seq> A::A(Seq& q);
6 Effects: The base engine is initialized with q.
void seed();
7 Effects: With b as the base engine, invokes b.seed().
void seed(result_type s);
8 Effects: With b as the base engine, invokes b.seed(s).
template<class Seq> void seed(Seq& q);
9 Effects: With b as the base engine, invokes b.seed(q).
```

+   10 A shall also satisfy the following additional requirements:
+   a) The complexity of each function shall not exceed the complexity of the corresponding function applied to the base engine.
+   b) The state of A shall include the state of its base engine. The size of A's state shall be no less than the size of the base engine.
+   c) Copying A's state (e.g., during copy construction or copy assignment) shall include copying the state of the base engine of A.
+   d) The textual representation of A shall include the textual representation of its base engine.

# 29.6.1.6 Random number distribution requirements [rand.req.dist]

1 A random number distribution (commonly shortened to distribution) d of type D is a function object returning values that are distributed according to an associated mathematical probability density function p(z) or according to an associated discrete probability function P(z_i). A distribution's specification identifies its associated probability function p(z) or P(z_i).

2 An associated probability function is typically expressed using certain externally-supplied quantities known as the parameters of the distribution. Such distribution parameters are identified in this context by writing, for example, p(z | a, b) or P(z_i | a, b), to name specific parameters, or by writing, for example, p(z | {p}) or P(z_i | {p}), to denote a distribution's parameters p taken as a whole.

3 Class D satisfies the requirements of a random number distribution if the expressions shown in Table 105 are valid and have the indicated semantics, and if D and its associated types also satisfy all other requirements of this section 29.6.1.6. In that Table and throughout this section,
a) T is the type named by D's associated result_type;
b) P is the type named by D's associated param_type;
c) d is a value of D, and x and y are (possibly const) values of D;
d) glb and lub are values of T respectively corresponding to the greatest lower bound and the least upper bound on the values potentially returned by d's operator(), as determined by the current values of d's parameters;
e) p is a (possibly const) value of P;
f) g, g1, and g2 are lvalues of a type satisfying the requirements of a uniform random bit generator [29.6.1.3];
g) os is an value of the type of some class template specialization basic_ostream<charT, traits>; and
h) is is an value of the type of some class template specialization basic_istream<charT, traits>;
where charT and traits are constrained according to Clauses 24 and 30.