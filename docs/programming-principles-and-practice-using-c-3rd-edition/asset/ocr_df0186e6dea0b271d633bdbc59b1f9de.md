# 21.3 Numerical algorithms

Most of the standard-library algorithms deal with data management issues: they copy, sort, search, etc. data. However, a few help with numerical computations. These numerical algorithms can be important when you compute, and they serve as examples of how you can express numerical algorithms within the STL framework.

There are a few STL-style standard-library numerical algorithms:

| Signature | Description |
| :--- | :--- |
| `x=accumulate(b,e,i)` | Add a sequence of values; e.g., for {a,b,c,d} produce i+a+b+c+d. The type of the result `x` is the type of the initial value `i`. |
| `x=inner_product(b,e,b2,i)` | Multiply pairs of values from two sequences and sum the results; e.g., for {a,b,c,d} and {e,f,g,h} produce i+a*e+b*f+c*g+d*h. The type of the result `x` is the type of the initial value `i`. |
| `r=partial_sum(b,e,r)` | Produce the sequence of sums of the first `n` elements of `[b:e)`; e.g., for {a,b,c,d} produce {a, a+b, a+b+c, a+b+c+d}. |
| `r=adjacent_difference(b,e,b2,r)` | Produce the sequence of differences between elements of `[b:e)`; e.g., for {a,b,c,d} produce {a,b-a,c-b,d-c}. |
| `iota(b,e,v)` | Fill the range `[b:e)` with the values `v, v+1, v+2, ...`. The values are computers using prefix `++`. |
| `x=midpoint(a,b)` | Compute the midpoint between `a` and `b`; roughly `(a+b)/2` without overflow |
| `x=gcd(a,b)` | `x` is the greatest common divisor of `a` and `b` |
| `x=lcm(a,b)` | `x` is the least common multiple of `a` and `b` |

We'll describe the first two here and leave it for you to explore the rest if you feel the need. There are also inclusive_scan(), exclusive_scan(), transform_inclusive_scan(), and transform_exclusive_scan() that are beyond the scope of this book.

# 21.3.1 Accumulate

The simplest and most useful numerical algorithm is accumulate(). In its simplest form, it adds a sequence of values:

```
template<Input_iterator In, Number T>
T accumulate(In first, In last, T init)
{
    while (first!=last) {
        init = init + *first;
        ++first;
    }
    return init;
}
```

Given an initial value, init, it simply adds every value in the [first:last) sequence to it and returns the sum. The variable in which the sum is computed, init, is often referred to as the accumulator. For example: