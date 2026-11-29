```
auto p2 = rotate({3,7});
```

For more examples, see §28.6.4.

# tuple<Types...> Helpers (§iso.20.4.2.4, §iso.20.4.2.9) (continues)

```
t=make_tuple(args)
```

Make tuple from args

t=forward_as_tuple(args) t is a tuple of rvalue references to the elements in args so you can forward the elements of arg through t

t=tie(args) t is a tuple of lvalue references to the elements of args so you can assign to the elements of args through t

# 986 Memory and Resources

# Chapter 34

# tuple<Types...> Helpers (continued) (§iso.20.4.2.4, §iso.20.4.2.9)

```
t=tuple_cat(args)
```

Concatenate tuples: args is one or more tuples;

t has the members of the tuples in args in order

```
tuple_size<T>::value
```

The number of elements of the tuple T

```
tuple_elements<N,T>::type
```

The type of the Nth element of the tuple T

```
get<N>(t)
```