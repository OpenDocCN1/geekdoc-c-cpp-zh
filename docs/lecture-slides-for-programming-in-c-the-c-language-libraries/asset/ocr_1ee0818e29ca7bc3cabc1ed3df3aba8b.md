# No Explicit Template Arguments to std::make_pair

+   Never provide explicit template arguments to std::make_pair.

+   Let x and y be objects of type X and Y, respectively.

+   What is wrong with the following code?

```
std::make_pair<X, Y>(x, y)
```

+   make_pair declared as:

```
template <class T1, class T2>
pair<V1, V2> make_pair(T1&& x, T2&& y);
```

where V1 and V2 are (except in special case) std::decay_t<T1> and
std::decay_t<T2>, respectively

+   If, for example, X and Y are int, then make_pair has two rvalue
+   reference parameters which cannot bind to the lvalues x and y.

+   Use make_pair(x, y) or sometimes pair<X, Y>(x, y).