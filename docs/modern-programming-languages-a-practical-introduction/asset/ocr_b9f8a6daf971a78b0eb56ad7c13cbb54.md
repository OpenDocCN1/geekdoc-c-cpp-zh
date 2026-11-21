gers. Note their different types as determined by ML. Although x and y look similar, the kinds of things you can do with them in ML are very different. In particular, a function that can take x as its parameter will apply only to tuples of three integers (values of type `int * int * int`). On the other hand, a function that can take y as its parameter will apply to all lists of integers—`int list` is the type of any list of integers, no matter what its length. The right choice depends on the problem being solved.

The empty list in ML can be written either as `nil` or just as `[]`. The empty list in ML has some slight peculiarities. Unlike with all other list constants, ML cannot tell the exact type of `[]`. Is it the empty list of integers? The empty list of strings?

```
- [];
val it = [] : 'a list
- nil;
val it = [] : 'a list
```

ML gives the type for the empty list as `'a list`. Names beginning with an apostrophe, like `'a` in this example, are type variables. A type variable stands for a type that is unknown. The type `'a list` might be translated into English as “a list of elements, type unknown.” A useful predefined function called `null` tests whether a list is empty:

```
- null [];
val it = true : bool
- null [1, 2, 3];
val it = false : bool
```

It is also possible to test whether a list is empty by comparing it for equality with the empty list, as in the expression `x = []`. But the function `null` is preferred for this, for reasons that will be described in the next section.

The `@` operator in ML is used to concatenate two lists, which of course must have the same type:

```
- [1, 2, 3] @ [4, 5, 6];
val it = [1,2,3,4,5,6] : int list
```

The `@` operator does for lists what the `^` operator does for strings. Both the parameters of `@` must be lists. The expression `1 @ [2, 3]` is incorrect. You would either have to write `[1] @ [2, 3]` or use a different operator, the `cons` operator, which is written as `::` (a double colon). Informally, you can think of the `cons` operator as gluing a new element onto the front of a list; for example, `1 :: [2, 3]` evaluates to the list `[1, 2, 3]`.

```
- val x = #"c" :: [];
```