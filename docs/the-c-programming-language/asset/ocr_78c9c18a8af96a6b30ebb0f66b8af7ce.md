| Numerical Algorithms (continued) (§iso.26.7) |
| These algorithms take input iterators |
|---|---|
| **p=partial_sum(b,o,out)** | Element `i` of `[out;p)` is the sum of elements `[b;b+i]` |
| **p=partial_sum(b,o,out,f)** | **partial_sum** using `f` instead of `+` |
| **p=adjacent_difference(b,o,out)** | Element `i` of `[out;p)` is `(+b+i)-(*b+i-1)` for `i>0`; if `e==b+0`, then `*out` is `*b` |
| **p=adjacent_difference(b,o,out,f)** | **adjacent_difference** using `f` instead of `-` |
| **iota(b,e,v)** | For each element in `[b:e)` assign `v+v;` thus the sequence becomes `v+1, v+2, ...` |

These algorithms generalize common operations such as computing a `sum` by letting them apply to all kinds of sequences and by making the operation applied to elements of those sequences a parameter.  For each algorithm, the general version is supplemented by a version applying the most common operator for that algorithm.

# 40.6.1 accumulate()

The simple version of **accumulate()** adds elements of a sequence using their `+` operator:

```
```cpp
template<typename In, typename T>
T accumulate(In first, In last, T init)
{
  for(; first!=last; ++first)  // for all elements in [first,last)
    init = init + *first;  // plus
  return init;
}
```
```

It can be used like this:

```
```cpp
void f(vector<int>& price, list<float>& incr)
{
  int i = accumulate(price.begin(),price.end(),0);  // accumulate in int
  double d = 0;
  d = accumulate(incr.begin(),incr.end(),d);  // accumulate in double

  int prod = accumulate(price.begin(),price.end(),1,[int a, int b]{ return a*b; });
  // ...
}
```
```

The type of the initial value passed determines the return type.

We can provide an initial value and an operation for "combining elements" as arguments to **accumulate()**, so **accumulate()** is not all about addition.

Extracting a value from a data structure is common operation for **accumulate()**.  For example:

```
```cpp
struct Record {
  // ...
  int unit_price;
  int number_of_units;
};
```
```