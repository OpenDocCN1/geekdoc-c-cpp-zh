| valarray<T> Member Operations (§iso.26.6.2.8) |
|---|
| va.swap(v2) | Exchange elements of va and va2; noexcept; |
| va.nv.size() | n is the number of elements of va |
| t=va.sum() | t is the sum of elements of va computed using += |
| t=va.min() | t is the smallest element of va found using < |
| t=va.max() | t is the largest element of va found using < |
| va2=va.shift(n) | Linear right shift of elements |
| va2=va.cshift(n) | Circular right shift of elements |
| va2=va.apply(f) | Apply t the value of each element va2[i] is va[f(i)] |
| va.resize(n,t) | Make va a valarray with n elements with the value t |
| va.resize(n) | va.resize(n,T()) |

There is no range checking: the effect of using a function that tries to access an element of an empty `valarray` is undefined.

Note that `resize()` does not retain any old values.

| valarray<T> Operations (§iso.26.6.2.6, §iso.26.6.2.7) |
|---|
| v or v2, but not both, can be a scalar; for arithmetic operations, the result is a valarray<T> |
| swap(va,va2) | va.swap(va2) |
| va3=va@va2 | Perform @ on elements of va and va2, yielding va3;
@ can be +, -, /, %, &, |, ^, <<, >>, &&, || |
| vb=v@v2 | Perform @ on elements of v and v2, yielding a valarray<bool>;
@ can be ==, !=, <, <=, >, >= |
| v2=@(v) | Perform @ on elements of v, yielding v2;
@ can be abs, acos, asin, atan, cos, cosh, exp, log, log10 |
| v3=atan2(v,v2) | Perform atan2() on elements of v and v2 |
| v3=pow(v,v2) | Perform pow() on v and v2 |
| p=begin(v) | p is a random-access iterator to the first element of v |
| p=end(v) | p is a random-access iterator to the one-beyond-the-last element of v |

The binary operations are defined for `valarrays` and for combinations of a `valarray` and its scalar type. A scalar type is treated as a `valarray` of the right size with every element having the scalar's value. For example:

```
void f(valarray<double>& v, valarray<double>& v2, double d)
{
    valarray<double> v3 = v*v2; // v3[i] = v[i]*v2[i] for all i
    valarray<double> v4 = v*d; // v4[i] = v[i]*d for all i
    valarray<double> v5 = d*v2; // v5[i] = d*v2[i] for all i
    valarray<double> v6 = cos(v); // v6[i] = cos(v[i]) for all i
}
```

These vector operations all apply their operations to each element of their operand(s) in the way indicated by the `+` and `cos()` examples. Naturally, an operation can be used only if the corresponding operation is defined for the scalar type. Otherwise, the compiler will issue an error when trying to specialize the operator or function.