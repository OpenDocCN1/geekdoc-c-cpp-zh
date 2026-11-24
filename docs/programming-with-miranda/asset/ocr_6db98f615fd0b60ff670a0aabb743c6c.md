Examples of partial applications which use reduce are now presented (employing the curried functions defined in Section 4.1.2):

```
anytrue       = reduce either False
sumlist       = reduce plus 0
divall        = reduce divide 1.0
product_times_ten = reduce times 10
```

```
Miranda reduce plus 0 [1,2,3]
6
```

```
Miranda sumlist [1,3,5]
9
```

A hand evaluation of the last application shows:

```
sumlist [1,3,5]
==> reduce (+) 0 [1,3,5]
==> (+) 1 ((+) 0 [3,5])
==> (+) 1 ((+) 3 (reduce (+) 0 [5]))
==> (+) 1 ((+) 3 ((+) 5 (reduce (+) 0 [])))
==> (+) 1 ((+) 3 ((+) 5 0))
==> (+) 1 ((+) 3 5)
==> (+) 1 8
==> 9
```

The function reduce is stack recursive, in that it stacks a growing unevaluated expression until the empty list is encountered. At this point it unstacks from the innermost right to the outermost left, combining them pairwise by means of application of the function parameter ff. In the unstacking phase, this can be seen as “folding” the list from the right, usually into a single value; hence the alternative name, foldr, which is used by the equivalent Miranda Standard Environment function.

The function reduce is not restricted to a single value result; it can also return an aggregate type, as illustrated in the following example:

```
do_nothing :: [*] -> [*]
do_nothing = reduce (:) []
```

```
Miranda do_nothing [1,5,8]
[1,5,8]
```

A hand evaluation shows how this works: