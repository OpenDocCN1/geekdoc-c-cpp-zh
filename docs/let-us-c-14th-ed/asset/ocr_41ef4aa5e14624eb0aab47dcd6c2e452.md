```
j = &num[0]; /* assign address of zeroth element */
for ( i = 0 ; i <= 5 ; i++ )
{
    printf ( "address = %u ", j ) ;
    printf ( "element = %d\n", *j ) ;
    j++ ; /* increment pointer to point to next location */
}
return 0 ;
}
```

The output of this program would be:

```
address = 65512 element = 24
address = 65516 element = 34
address = 65520 element = 12
address = 65524 element = 44
address = 65528 element = 56
address = 65532 element = 17
```

In this program, to begin with, we have collected the base address of the array (address of the 0th element) in the variable j using the statement,

```
j = &num[0]; /* assigns address 65512 to j */
```

When we are inside the loop for the first time, j contains the address 65512, and the value at this address is 24. These are printed using the statements,

```
printf ( "address = %u ", j ) ;
printf ( "element = %d\n", *j ) ;
```

On incrementing j, it points to the next memory location of its type (that is location no. 65516). But to location no. 65516 contains the second element of the array, therefore when the printf( ) statements are executed for the second time, they print out the second element of the array and its address (i.e., 34 and 65516)... and so on till the last element of the array has been printed.

Obviously, a question arises as to which of the above two methods should be used when. Accessing array elements by pointers is always faster than accessing them by subscripts. However, from the point of view of convenience in programming, we should observe the following: