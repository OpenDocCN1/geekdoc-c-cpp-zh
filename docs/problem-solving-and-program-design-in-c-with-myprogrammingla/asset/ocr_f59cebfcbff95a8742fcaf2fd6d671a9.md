# FIGURE 7.5
Data Areas Before Return from fill_array (x, 5, 1);

![](bbox=[0.32, 0.1, 0.83, 0.46])

Notice that C stores the address of the type int variable x[0] in list. In fact, the call fill_array(&x[0], 5, 1); would execute exactly like the call above. However, this call may lead the reader of the code to expect that fill_array may be using only the array element x[0] as an output argument. For readability, you should use the name of an array (with no subscript) when you call a function that processes the list the array represents.

# Use of *list Instead of list[] in a Formal Parameter List

In the declaration for function fill_array, we can use either parameter declaration:

```
int list[]
int *list
```

The first tells us that the actual argument is an array. However, because C implements arrays using pointers, the second declaration would be equally valid for an integer array parameter. In this text, we will usually use the first form to declare a parameter representing an array, saving the second form to represent simple output parameters. You should take care, however, to remember that a formal parameter of the form type1 *param is compatible with an actual argument that is an array of type1 values.