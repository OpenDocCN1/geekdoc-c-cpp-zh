# 13 Type Size

Each data type has a size, which is the number of bytes (see Chapter 3 [Storage], page 12) that it occupies in memory. To refer to the size in a C program, use `sizeof`. There are two ways to use it:

# sizeof expression

This gives the size of *expression*, based on its data type. It does not calculate the value of *expression*, only its size, so if *expression* includes side effects or function calls, they do not happen. Therefore, `sizeof` is always a compile-time operation that has zero run-time cost.

A value that is a bit field (see Section 15.7 [Bit Fields], page 79) is not allowed as an operand of `sizeof`.

For example,

```
double a;
```

```
i = sizeof a + 10;
```

sets `i` to 18 on most computers because `a` occupies 8 bytes.

Here's how to determine the number of elements in an array `array`:

```
(sizeof array / sizeof array[0])
```

The `sizeof array` gives the size of the array, not the size of a pointer to an element. However, if *expression* is a function parameter that was declared as an array, that variable really has a pointer type (see Section 22.14.1 [Array Parm Pointer], page 133), so the result is the size of that pointer.

# sizeof (type)

This gives the size of *type*. For example,

```
i = sizeof (double) + 10;
```

is equivalent to the previous example.

You can't apply `sizeof` to an incomplete type (see Section 15.19 [Incomplete Types], page 87), nor `void`. Using it on a function type gives 1 in GNU C, which makes adding an integer to a function pointer work as desired (see Section 14.10 [Pointer Arithmetic], page 66).

**Warning:** When you use `sizeof` with a type instead of an expression, you must write parentheses around the type.

**Warning:** When applying `sizeof` to the result of a cast (see Section 24.1 [Explicit Type Conversion], page 154), you must write parentheses around the cast expression to avoid an ambiguity in the grammar of C. Specifically,

sizeof (int) -x

parses as

```
(sizeof (int)) - x
```

If what you want is

```
sizeof ((int)-x)
```

you must write it that way, with parentheses.