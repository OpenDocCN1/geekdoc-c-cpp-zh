Now we will try to correlate the following two facts, which we have already learnt:

+   (a) Array elements are always stored in contiguous memory locations.

+   (b) A pointer when incremented always points to an immediately next location of its type.

Suppose we have an array,

```
int num[] = { 24, 34, 12, 44, 56, 17 };
```

The following figure shows how this array is located in memory.

| 23 | 34 | 12 | 44 | 56 | 17 |
|---|---|---|---|---|---|
| 4001 | 4003 | 4005 | 4007 | 4009 | 4011 |

Figure 2.1

Here is a program that prints out the memory locations in which the elements of this array are stored.

```
/* Program 16 */
main()
{
int num[] = { 24, 34, 12, 44, 56, 17 };
int i = 0;
while ( i <= 5 )
{
printf( "\nelement no. %d", i );
```

```
printf( "address = %u", &num[i] ) ;
i++ ;
}
}
```

The output of this program would be:

```
element no. 0 address = 4001
element no. 1 address = 4003
element no. 2 address = 4005
element no. 3 address = 4007
element no. 4 address = 4009
element no. 5 address = 4011
```

Note that the array elements are stored in contiguous memory locations, each element occupying two bytes, since it is an integer array. When you run this program, you may get different addresses, but what is promised is that each subsequent address would be 2 bytes greater than its immediate predecessor.

Our next two programs show two ways in which we can access the elements of this array. The first one uses the subscript notation.

```
/* Program 17 */
(main)
{
int num[] = { 24, 34, 12, 44, 56, 17 };
int i = 0;
while ( i <= 5 )
{
printf( "\naddress = %u ", &num[i] );
printf( "element = %d", num[i] );
i++;
}
}
```