# 13.3.3.2 Ranking implicit conversion sequences [over.ics.rank]

1 This subclause defines a partial ordering of implicit conversion sequences based on the relationships _better conversion sequence_ and _better conversion_. If an implicit conversion sequence S1 is defined by these rules to be a better conversion sequence than S2, then it is also the case that S2 is a _worse conversion sequence_ than S1. If conversion sequence S1 is neither better than nor worse than conversion sequence S2, S1 and S2 are said to be _indistinguishable conversion sequences_.

2 When comparing the basic forms of implicit conversion sequences (as defined in 13.3.3.1)

+   (2.1) — a standard conversion sequence (13.3.3.1.1) is a better conversion sequence than a user-defined conversion sequence or an ellipsis conversion sequence, and

+   (2.2) — a user-defined conversion sequence (13.3.3.1.2) is a better conversion sequence than an ellipsis conversion sequence (13.3.3.1.3).

3 Two implicit conversion sequences of the same form are indistinguishable conversion sequences unless one of the following rules applies:

+   (3.1) — List-initialization sequence L1 is a better conversion sequence than list-initialization sequence L2 if

+   (3.1.1) — L1 converts to std::initializer_list<X> for some X and L2 does not, or, if not that,

+   (3.1.2) — L1 converts to type "array of N1 T", L2 converts to type "array of N2 T", and M1 is smaller than N2, even if one of the other rules in this paragraph would otherwise apply. [ Example:

```
void f1(int); // #1
void f1(std::initializer_list<long>); // #2
void g() { f1({42}); } // chooses #2

void f2(std::pair<const char*, const char*>); // #3
void f2(std::initializer_list<std::string>); // #4
void g2() { f2({"foo","bar"}); } // chooses #4
```

+   — end example]

+   (3.2) — Standard conversion sequence S1 is a better conversion sequence than standard conversion sequence S2 if

+   (3.2.1) — S1 is a proper subsequence of S2 (comparing the conversion sequences in the canonical form defined by 13.3.3.1.1, excluding any Lvalue Transformation; the identity conversion sequence is considered to be a subsequence of any non-identity conversion sequence) or, if not that,

+   (3.2.2) — the rank of S1 is better than the rank of S2, or S1 and S2 have the same rank and are distinguishable by the rules in the paragraph below, or, if not that,

+   (3.2.3) — S1 and S2 are reference bindings (8.6.3) and neither refers to an implicit object parameter of a non-static member function declared without a ref-qualifier, and S1 binds an rvalue reference to an rvalue and S2 binds an lvalue reference [ Example:

```
int i;
int f1();
int f1();
int& f2();
int g(const int&);
int g(const int&&); // calls g(const int&)
int j = g(i); // calls g(const int&)
int k = g(f1()); // calls g(const int&&)
int l = g(f2()); // calls g(const int&&)

struct A {
    A& operator<<(int);
```