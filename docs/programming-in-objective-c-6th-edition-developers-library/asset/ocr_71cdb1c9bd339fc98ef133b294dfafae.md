elements of an array. If `valuesPtr` is defined as mentioned previously and is set pointing to the first element of `values`, you can use the expression

```
*valuesPtr
```

to access the first integer of the `values` array (that is, `values[0]`). To reference `values[3]` through the `valuesPtr` variable, you can add 3 to `valuesPtr` and then apply the indirection operator:

```
*(valuesPtr + 3)
```

In general, you can use the expression

```
*(valuesPtr + i)
```

to access the value contained in `values[i]`.

So, to set `values[10]` to 27, you write the following expression:

```
values[10] = 27;
```

Or, using `valuesPtr`, you write this:

```
*(valuesPtr + 10) = 27;
```

To set `valuesPtr` to point to the second element of the `values` array, you apply the address operator to `values[1]` and assign the result to `valuesPtr`:

```
valuesPtr = &values[1];
```

If `valuesPtr` points to `values[0]`, you can set it to point to `values[1]` by simply adding 1 to the value of `valuesPtr`:

```
valuesPtr += 1;
```

This is a perfectly valid expression in Objective-C and can be used for pointers to any data type.

In general, if `a` is an array of elements of type `x`, `px` is of type “pointer to x,” and `i` and `n` are integer constants or variables, the statement

```
px = a;
```

sets `px` to point to the first element of `a`, and the expression

```
*(px + i)
```

subsequently references the value contained in `a[i]`. Furthermore, the statement

```
px += n;
```

sets `px` to point to `n` elements further in the array, no matter what type of element the array contains.

Suppose that `fractionsPtr` points to a fraction stored inside an array of fractions. Further suppose that you want to add it to the fraction contained in the next element of the array and assign the result to the `Fraction` object `result`. You could do this by writing the following:

Click here to view code image

```
result = [*fractionsPtr add: *(fractionsPtr + 1)];
```