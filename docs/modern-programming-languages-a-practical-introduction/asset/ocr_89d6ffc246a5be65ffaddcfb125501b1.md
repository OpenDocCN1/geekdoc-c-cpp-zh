Actually, there is still one minor difference between the `mylist` type constructor and the predefined `list` type constructor: the predefined `:` function is an operator, while `CONS` is not. This is trivial to fix. How new ML operators are defined won't be shown in any detail, but here is an example to whet your appetite:

```
- infixr 5 CONS;
infixr 5 CONS
- 1 CONS 2 CONS NIL;
val it = 1 CONS 2 CONS NIL : int mylist
```

Now you can write `1 CONS 2 CONS NIL` just as you can write `1::2::nil` using the predefined list types. (The `infixr` statement declares that the function in question should now be treated as a right-associative binary operator. The `5` in the example is the precedence level—in ML, this is the same precedence level as the `::` operator.)

The `mylist` type constructor shows how a recursively defined datatype can be used for polymorphic lists. The same trick can be used for polymorphic binary trees. Here is the datatype definition:

```
datatype 'a data tree =
    Empty
  | Node of 'a data tree * 'a * 'a data tree;
```

In this definition, a tree can be empty or can consist of a left child, a data element, and a right child. The type variable `'data` is the type of the element stored in the node. This illustration shows some possible values of type `int tree`:

![](bbox=[0.335, 0.55, 0.69, 0.635])

![](bbox=[0.305, 0.65, 0.715, 0.805])

This ML session constructs the values pictured above: