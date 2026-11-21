![](bbox=[0.39, 0.15, 0.67, 0.37])

For a contrast, it is instructive to see how this is done in a lower-level language. In C, for example, a quicksort function that takes a comparison function as a parameter is declared this way:

```
void quicksort(void *list[], int (*lt)(void *, void *));
```

This declares a function called quicksort whose first parameter list is an array of addresses of the items to be sorted and whose second parameter lt is the address of a suitable comparison function. The C language does not allow you to pass a function as a parameter, but it allows you to pass the address of a function. In C this important distinction is very visible to the programmer. If lt were a function, you would write lt(11,12) in the usual way to call it with the parameters i1 and i2. But since lt is the address of a function, you must write (*lt)(11,12). (The expression (*lt) performs an operation called dereferencing. It says, in effect, “take the thing to which it points.”) No nesting link is required since functions cannot be nested in C.

# 12.8 Long-Lived Functions

There is one final complication to consider: some languages allow function values to persist after the function that created them has returned. That has not happened in any of the examples so far: quicksort creates a split function and uses it internally, but there is no way for that split to be used outside of quicksort—no way for it to be used after quicksort returns. The addXtoAll function creates an addX function and passes it to another function, but again there is no way for that addX function to be used after addXtoAll returns.