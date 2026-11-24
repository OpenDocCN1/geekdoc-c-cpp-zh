can be used to access the first integer of the `values` array, that is,
`values[0]`. To reference `values[3]` through the `valuesPtr` variable,
you can add 3 to `valuesPtr` and then apply the indirection operator:

```
*(valuesPtr + 3)
```

In general, the expression

```
*(valuesPtr + i)
```

can be used to access the value contained in `values[i]`.

So, to set `values[10]` to 27, you could obviously write the expression

```
values[10] = 27;
```

or, using `valuesPtr`, you could write

```
*(valuesPtr + 10) = 27;
```

To set `valuesPtr` to point to the second element of the `values` array, you
can apply the address operator to `values[1]` and assign the result to
`valuesPtr`:

```
valuesPtr = &values[1];
```

If `valuesPtr` points to `values[0]`, you can set it to point to `values[1]`
by simply adding 1 to the value of `valuesPtr`:

```
valuesPtr += 1;
```

This is a perfectly valid expression in C and can be used for pointers to *any*
data type.

So, in general, if `a` is an array of elements of type `x`, `px` is of type “pointer to
x,” and `i` and `n` are integer constants or variables, the statement

```
px = a;
```

sets `px` to point to the first element of `a`, and the expression

```
*(px + i)
```

subsequently references the value contained in `a[i]`. Furthermore, the
statement

```
px += n;
```

sets `px` to point `n` elements farther in the array, *no matter what type of element*
is contained in the array.

The increment and decrement operators `++` and `--` are particularly handy when
dealing with pointers. Applying the increment operator to a pointer has the same
effect as adding one to the pointer, while applying the decrement operator has