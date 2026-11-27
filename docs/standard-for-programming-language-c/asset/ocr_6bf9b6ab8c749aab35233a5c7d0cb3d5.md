```
template<class RandomAccessIterator,
 class Hash = hash<typename iterator_traits<RandomAccessIterator>::value_type>,
 class BinaryPredicate = equal_to<>>
boyer_moore_horspool_searcher(RandomAccessIterator, Hash, BinaryPredicate>
 make_boyer_moore_horspool_searcher(
 RandomAccessIterator pat_first,
 RandomAccessIterator pat_last,
 Hash hf = Hash(),
 BinaryPredicate pred = BinaryPredicate());
```

// 20.14.15, hash function primary template

```
template <class T>
struct hash;
```

// 20.14.16, default functor traits

```
template <class T = void>
struct default_order;
```

```
template <class T = void>
using default_order_t = typename default_order<T>::type;
```

// 20.14.11, function object binders

```
template <class T>
constexpr bool is_bind_expression_v = is_bind_expression<T>::value;
template <class T>
constexpr int is_placeholder_v = is_placeholder<T>::value;
}
```

[Example: If a C++ program wants to have a by-element addition of two vectors a and b containing double
and put the result into a, it can do:
transform(a.begin(), a.end(), b.begin(), a.begin(), plus<double>());
— end example]

[Example: To negate every element of a:
transform(a.begin(), a.end(), a.begin(), negate<double>());
— end example]

# 20.14.2 Definitions [func.def]

+   1 The following definitions apply to this Clause:
+   2 A call signature is the name of a return type followed by a parenthesized comma-separated list of zero or
+   more argument types.
+   3 A callable type is a function object type (20.14) or a pointer to member.
+   4 A callable object is an object of a callable type.
+   5 A call wrapper type is a type that holds a callable object and supports a call operation that forwards to that
+   object.
+   6 A call wrapper is an object of a call wrapper type.
+   7 A target object is the callable object held by a call wrapper.

# 20.14.3 Requirements [func.require]

+   1 Define INVOKE (f, t1, t2, ..., tN) as follows: