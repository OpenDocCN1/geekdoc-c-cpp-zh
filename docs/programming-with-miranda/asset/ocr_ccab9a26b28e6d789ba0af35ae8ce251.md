```
Miranda get_fifth ::
[*]->*
```

```
Miranda get_second ["a","bb","ccc"]
bb
```

A hand evaluation of the above application of `get_second` shows:

```
get_second ["a","bb","c"]
==> (get_nth 2) ["a","bb","ccc"]
==> get_nth 2 ["a","bb","ccc"]
==> get_nth 1 ["bb","ccc"]
==> "bb"
```

The partial application of (get_nth 2) thus generates an intermediate function, waiting for application to a final argument in order to generate a result. A partial application may also be used as an actual parameter to another function; the expressive power of this feature will become evident later in this chapter during the discussion of _higher order functions_.

# ## 4.1.2 Partially applied operators

The Miranda arithmetic and relational operators all have an underlying infix format. This means that they cannot be partially applied. For example, both of the following definitions will fail:

```
wrong_inc = 1 +
wrong_inc = + 1
```

It is, of course, possible to define simple, prefix, curried functions which do the same as their operator equivalents and can then be partially applied:

```
plus :: num -> num -> num
plus x y = x + y
inc = plus 1
```

As there are not many operators, this approach provides a brief, simple and pragmatic solution. An alternative approach is to use the Miranda _operator section_ mechanism. With this approach _any_ dyadic operator (that is, an operator taking two arguments) may be used in a prefix, curried manner by surrounding it with brackets.