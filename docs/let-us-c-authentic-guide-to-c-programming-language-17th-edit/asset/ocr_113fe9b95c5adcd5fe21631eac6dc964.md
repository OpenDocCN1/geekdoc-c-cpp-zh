The output of this program would be:

```
address = 65512 element = 34
address = 65516 element = 34
address = 65520 element = 12
address = 65524 element = 44
address = 65528 element = 56
address = 65532 element = 17
```

To understand this output, let us first see how the array elements are arranged in memory. This is shown in Figure 13.2.

![](bbox=[0.11, 0.44, 0.78, 0.5])

Figure 13.2

In the program, to begin with, we have collected the base address of the array (address of the 0th element) in the variable j using the statement,

```
j = &num[0] ; /* assigns address 65512 to j */
```

When we are inside the loop for the first time, j contains the address 65512, and the value at this address is 24. These are printed using the statement,

```
printf ( "address = %u element = %d\n", j, *j ) ;
```

On incrementing j, it points to the next memory location of its type (that is location no. 65516). But location no. 65516 contains the second element of the array, therefore when printf() is executed for the second time, it prints out the second element of the array and its address (i.e., 34 and 65516)... and so on till the last element of the array.

So now we know how to access array elements using subscript and using pointer. Obviously, a question arises as to which of the two methods should be used when? Accessing array elements by pointers is always