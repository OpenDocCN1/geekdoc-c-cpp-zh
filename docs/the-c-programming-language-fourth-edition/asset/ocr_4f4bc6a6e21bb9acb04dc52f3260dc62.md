The simplest definition of “N depends on a template parameter T” would be “N is a member of T.”

Unfortunately, this doesn’t quite suffice; addition of Quads (§26.3) is a counter-example.

# Section 26.3.1

# Dependent Names

Consequently, a function call is said to *depend on* a template argument if and only if one of these conditions holds:

+   [1] The type of the actual argument depends on a template parameter T according to the type deduction rules (§23.5.2), for example, f(T(I)), f(t), f(g(t)), and f(&t), assuming that t is a T.

+   [2] The function called has a parameter that depends on T according to the type deduction rules (§23.5.2), for example, f(T), f(list<T>&), and f(const T*).

Basically, the name of a called function is dependent if it is obviously dependent by looking at its arguments or at its formal parameters. For example:

```
template<typename T>

T f(T a)
{

return g(a);

// OK: a is a dependent name and therefore so is g
```