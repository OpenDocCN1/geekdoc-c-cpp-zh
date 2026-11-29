Where the result is a **valarray**, its length is the same as its **valarray** operand. If the lengths of the two arrays are not the same, the result of a binary operator on two **valarrays** is undefined.

These **valarray** operations return new **valarrays** rather than modifying their operands. This can be expensive, but it doesn't have to be when aggressive optimization techniques are applied. For example, if **v** is a **valarray**, it can be scaled like this: `v*=0.2`, and this: `v/=1.3`. That is, applying a scalar to a vector means applying the scalar to each element of the vector. As usual, `*=` is more concise than a combination of `*` and `=` ($\S 18.3.1$) and easier to optimize.

Note that the non-assignment operations construct a new **valarray**. For example:

```
```cpp
double incr(double d) { return d+1; }
void f(valarray<double>& v)
{
    valarray<double> v2 = v.apply(incr);  // produce incremented valarray
    // ...
}
```
```

This does not change the value of **v**. Unfortunately, `apply()` does not accept a function object ($\S 3.4.3$, $\S 11.4$) as an argument.

The logical and cyclic shift functions, `shift()` and `cshift()`, return a new **valarray** with the elements suitably shifted and leave the original one unchanged. For example, the cyclic shift `v2=v.cshift(n)` produces a **valarray** so that `v2[i]=v[(i+n)% size()]`. The logical shift `v3=v.shift(n)` produces a **valarray** so that `v3[i]=v[i+n]` if `i+n` is a valid index for `v`. Otherwise, the result is the default element value. This implies that both `shift()` and `cshift()` shift left when given a positive argument and right when given a negative argument. For example:

```
```cpp
void f()
{
    int alpha[] = { 1, 2, 3, 4, 5, 6, 7, 8};
    valarray<int> vi(alpha,8);      // 1, 2, 3, 4, 5, 6, 7, 8
    valarray<int> v2 = vi.shift(2); // 3, 4, 5, 6, 7, 8, 0, 0
    valarray<int> v3 = v<<2;        // 4, 8, 12, 16, 20, 24, 28, 32
    valarray<int> v4 = v.>2;        // 0, 0, 1, 2, 3, 4, 5, 6
    valarray<int> v5 = v<<2;        // 0, 0, 0, 1, 1, 1, 1, 2
    valarray<int> v6 = v.cshift(2); // 3, 4, 5, 6, 7, 8, 1, 2
    valarray<int> v7 = v.cshift(-2);// 7, 8, 1, 2, 3, 4, 5, 6
}
```
```

For **valarrays**, `>>` and `<<` are bit shift operators, rather than element shift operators or I/O operators. Consequently, `<<=` and `>>=` can be used to shift bits within elements of an integral type. For example:

```
```cpp
void f(valarray<int> vi, valarray<double> vd)
{
    vi <<2;       // vi[i]<<(i<<2) for all elements of vi
    vd <<2;       // error: shift is not defined for floating-point values
}
```
```

All of the operators and mathematical functions on **valarrays** can also be applied to **slice_arrays** ($\S 40.5.5$), **galice_arrays** ($\S 40.5.6$), **mask_arrays** ($\S 40.5.2$), **indirect_arrays** ($\S 40.5.2$), and