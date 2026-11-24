```
shorterthan :: (num, [*]) -> bool
shorterthan (0, alist) = False
shorterthan (n, []) = True
shorterthan (n, front : rest) = shorterthan (n - 1, rest)
```

# Exercise 3.9

Use structural induction to design the function mytake, which works similarly to mydrop but takes the first n items in a list and discards the rest.

The type of the function is:

```
(num, [*]) -> [*]
```

The general case is:

```
mytake (n, front : rest) = ??
```

There are two parameters of recursion; the inductive hypothesis must therefore assume that take (n - 1, rest) evaluates to an appropriate list. The inductive step is to construct a list of the front value (which must be retained) with that list:

```
mytake (n, front : rest)
= front : mytake (n - 1, rest)
```

The terminating cases are:

+   1. Taking no elements; this must just give an empty list:

```
mytake (0, alist) = []
```

+   2. Attempting to take some items from an empty list; this is an error:

```
mytake (n, []) = error "take: list too small"
```

Notice that asking for zero items from an empty list is covered by mytake (0, alist) and therefore this pattern must appear first.

The final code is:

```
mytake :: (num, [*]) -> [*]
mytake (0, alist) = []
mytake (n, []) = error "mytake: list too small"
mytake (n, front : rest)
= front : mytake (n - 1, rest)
```

This approach deals with negative numbers in the same manner as the first definition of mydrop.