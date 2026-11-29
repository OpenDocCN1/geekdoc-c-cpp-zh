```
int (*q)[4];
```

To begin with, q holds the base address of the zeroth 1-D array, i.e. 4001 (refer Figure 2.4). This address is then assigned to p, an int pointer, and then using this pointer all elements of the zeroth 1-D array are accessed. Next time through the loop when i takes a value 1, the expression q + i fetches the address of the first 1-D array. This is because, q is a pointer to zeroth 1-D array and adding 1 to it would give us the address of the next 1-D array. This address is once again assigned to p, and using it all elements of the next 1-D array are accessed.

In the third function print(), the declaration of q looks like this:

```
int q[][4];
```

This is same as int ( *q )[4], where q is pointer to an array of 4 integers. The only advantage is that we can now use the more familiar expression q[i][j] to access array elements. We could have used the same expression in show() as well.

# Three Dimensional Arrays

Consider the following array declaration:

```
int a[3][4][2] = {
    {
        {2, 4},
        {7, 8},
        {3, 4},
        {5, 6}
    },
    {
        {7, 6},
        {3, 4},
        {5, 3},
```

```
{2, 3}
},
}
};
```

Here a is a 3-dimensional array. A 3-D array can be thought of as an array of arrays of arrays. The outer array has three elements, each of which is a two-dimensional array of four rows, each of which is a one-dimensional array of two elements. In other words, a one-dimensional array of two elements is constructed first. Then four such one-dimensional arrays are placed one below the other to give a two-dimensional array containing four rows. Then three such two-dimensional arrays are placed one behind the other to yield a three-dimensional array containing three 2-dimensional arrays. In the array declaration note how the commas have been given. Following figure would possibly help you in visualising the situation better.

![](bbox=[0.52, 0.63, 0.98, 0.92])

Figure 2.5