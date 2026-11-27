```
A(&<T&&, int*); // #2
enum { value };
};
template <class T, int N = T::value> A(T&&, int*) -> A<T>; // #3
A a1, O; // uses #1 to deduce A<int> and initializes with #1
A b(a, O); // uses #3 (not #2) to deduce A<A<int>&>& and initializes with #1
— end example] or, if not that,
```

(1.7) — F1 is not a function template specialization and F2 is a function template specialization or, if not that,

(1.8) — F1 and F2 are function template specializations, and the function template for F1 is more specialized than the template for F2 according to the partial ordering rules described in 14.5.6.2.

2 If there is exactly one viable function that is a better function than all other viable functions, then it is the one selected by overload resolution; otherwise the call is ill-formed.132 [Example:

```
void Fcn(const int*, short);
void Fcn(int*, int);

int i;
short s = 0;

void f() {
    Fcn(&i, s); // is ambiguous because &i → int* is better than &i → const int*
                // but s → short is also better than s → int

    Fcn(&i, 1L); // calls Fcn(int*, int), because &i → int* is better than &i → const int*
                 // and 1L → short and 1L → int are indistinguishable

    Fcn(&i, 'c'); // calls Fcn(int*, int), because &i → int* is better than &i → const int*
                  // and c → int is better than c → short
}
— end example]
```

3 If the best viable function resolves to a function for which multiple declarations were found, and if at least two of these declarations — or the declarations they refer to in the case of using-declarations — specify a default argument that made the function viable, the program is ill-formed. [Example:

```
namespace A {
    extern "C" void f(int = 5);
}
namespace B {
    extern "C" void f(int = 5);
}

using A::f;
using B::f;

void use() {
    f(3); // OK, default argument was not used for viability
}
```

132) The algorithm for selecting the best viable function is linear in the number of viable functions. Run a simple tournament to find a function W that is not worse than any opponent it faced. Although another function F that W did not face might be at least as good as W, F cannot be the best function because at some point in the tournament F encountered another function G such that F was not better than G. Hence, W is either the best function or there is no best function. So, make a second pass over the viable functions to verify that W is better than all other functions.