Here, I assume that passing the address of the first element is a way to create an iterator to the first element of `My_container` and that `My_container` has a `size()`.

# ## 33.4 Function Objects

Many of the standard algorithms take function objects (or functions) as arguments to control the way they work. Common uses are comparison criteria, predicates (functions returning `bool`), and arithmetic operations. In `<functional>`, the standard library supplies a few common function objects:

| Predicates (§iso.20.8.5, §iso.20.8.6, §iso.20.8.7) | |
|---|---|
| `p=equal_to<T>(x,y)` | `p(x,y)` means `x==y` when `x` and `y` are of type `T` |
| `p=not_equal_to<T>(x,y)` | `p(x,y)` means `x!=y` when `x` and `y` are of type `T` |
| `p=greater<T>(x,y)` | `p(x,y)` means `x>y` when `x` and `y` are of type `T` |
| `p=less<T>(x,y)` | `p(x,y)` means `x<y` when `x` and `y` are of type `T` |
| `p=greater_equal<T>(x,y)` | `p(x,y)` means `x>=y` when `x` and `y` are of type `T` |
| `p=less_equal<T>(x,y)` | `p(x,y)` means `x<=y` when `x` and `y` are of type `T` |
| `p=logical_and<T>(x,y)` | `p(x,y)` means `x&&y` when `x` and `y` are of type `T` |
| `p=logical_or<T>(x,y)` | `p(x,y)` means `x||y` when `x` and `y` are of type `T` |
| `p=logical_not<T>(x)` | `p(x)` means `!x` when `x` is of type `T` |
| `p=bit_and<T>(x,y)` | `p(x,y)` means `x&y` when `x` and `y` are of type `T` |
| `p=bit_or<T>(x,y)` | `p(x,y)` means `x|y` when `x` and `y` are of type `T` |
| `p=bit_xor<T>(x,y)` | `p(x,y)` means `x^y` when `x` and `y` are of type `T` |

For example:

```
```cpp
vector<int> v;
// ...
sort(v.begin(),v.end(),greater<int>());        // sort v into decreasing order
```
```

Such predicates are roughly equivalent to simple lambdas. For example:

```
```cpp
vector<int> v;
// ...
sort(v.begin(),v.end(),[](int a, int b) { return a>b; });    // sort v into decreasing order
```
```

Note that `logical_and` and `logical_or` always evaluate both their arguments (`&&` and `||` do not).

| Arithmetic Operations (§iso.20.8.4) | |
|---|---|
| `f=plus<T>(x,y)` | `f(x,y)` means `x+y` when `x` and `y` are of type `T` |
| `f=minus<T>(x,y)` | `f(x,y)` means `x-y` when `x` and `y` are of type `T` |
| `f=multiplies<T>(x,y)` | `f(x,y)` means `x*y` when `x` and `y` are of type `T` |
| `f=divides<T>(x,y)` | `f(x,y)` means `x/y` when `x` and `y` are of type `T` |
| `f=modulus<T>(x,y)` | `f(x,y)` means `x%y` when `x` and `y` are of type `T` |
| `f=negate<T>(x)` | `f(x)` means `-x` when `x` is of type `T` |