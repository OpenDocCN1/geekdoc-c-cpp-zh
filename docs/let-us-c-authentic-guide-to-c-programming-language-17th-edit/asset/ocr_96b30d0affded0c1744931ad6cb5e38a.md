Here, the address of the zeroth element and the number of elements in the array are being passed to the display1( ) function. The for loop accesses the array elements using pointers. Note that it is necessary to pass the total number of elements in the array, otherwise the function would not know when to terminate the for loop.

Same parameters are also being passed to display2( ). But they are received in a different form

```
void display2( int j[], int n )
```

Here, though j is still an integer pointer, the array notation gives the convenience of accessing the array elements using the expression j[ i ], without being required to perform any pointer arithmetic on j.

Note that the address of the zeroth element (often called the base address) can also be passed by just passing the name of the array. Thus, the following two function calls are same:

```
display1( &num[0], 6 );
display1( num, 6 );
```

# The Real Thing

If you have grasped the concept of storage of array elements in memory and the arithmetic of pointers, here is some real food for thought. Once again consider the following array:

```
int num[] = { 24, 34, 12, 44, 56, 17 };
```

We know, that on mentioning the name of the array, we get its base address. Thus, by saying *num, we would be able to refer to the zeroth element of the array, that is, 24. One can easily see that *num and *( num + 0 ) both refer to 24.

Similarly, by saying *( num + 1 ), we can refer the first element of the array, that is, 34. In fact, this is what the C compiler does internally. When we say, num[ i ], the C compiler internally converts it to *( num + i ). This means that all the following notations are same:

```
num[i]
*( num + i )
*( i + num )
i[ num ]
```