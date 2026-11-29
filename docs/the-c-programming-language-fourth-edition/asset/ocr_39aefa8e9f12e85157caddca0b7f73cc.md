Perform atan2() on elements of v and v2

```
v3=pow(v,v2)
```

Perform pow() on v and v2

p=begin(v) p is a random-access iterator to the first element of v

ptg10564057

p=end(v) p is a random-access iterator to the one-beyond-the-last element of v The binary operations are defined for valarrays and for combinations of a valarray and its scalar type. A scalar type is treated as a valarray of the right size with every element having the scalar's value. For example:

```
void f(valarray<double>& v, valarray<double>& v2, double d)
{
valarray<double> v3 = v*v2; // v3[i] = v[i]*v2[i] for all i
valarray<double> v4 = v*d; // v4[i] = v[i]*d for all i valarray<double>
v5 = d*v2; // v5[i] = d*v2[i] for all i valarray<double> v6 = cos(v); //
v6[i] = cos(v[i]) for all i
}
```

These vector operations all apply their operations to each element of their operand(s) in the way indicated by the * and cos() examples. Naturally, an operation can be used only if the corresponding operation is defined for the scalar type. Otherwise, the compiler will issue an error when trying to specialize the operator or function.

# Section 40.5.3

# Operations

Where the result is a valarray, its length is the same as its valarray operand. If the lengths of the two arrays are not the same, the result of a