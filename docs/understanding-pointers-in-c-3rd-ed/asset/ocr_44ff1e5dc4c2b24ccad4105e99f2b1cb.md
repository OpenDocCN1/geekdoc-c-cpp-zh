```
/* Program 8 */
main()
{
    int a = 10 ;
    int b = 20 ;

    swapr( &a, &b ) ;
    printf( "\na = %d", a ) ;
    printf( "\nb = %d", b ) ;
}
```

```
swapr( int *x, int *y )
{
    int t ;

    t = *x ;
    *x = *y ;
    *y = t ;
}
```

The output of the above program would be:

a = 20
b = 10

Using ‘call by reference’ intelligently we can make a function return more than one value at a time, which is not possible ordinarily. This is shown in the program given below.

```
/* Program 9 */
main()
{
    int radius ;
    float area, perimeter ;

    printf( "\nEnter radius of a circle " ) ;
    scanf( "%d", &radius ) ;
```

```
areaperi ( radius, &area, &perimeter ) ;
printf( "Area = %f", area ) ;
printf( "\nPerimeter = %f", perimeter ) ;
```

```
areaperi ( int r, float *a, float *p )
{
    *a = 3.14 * r * r ;
    *p = 2 * 3.14 * r ;
}
```

And here is the output...

Enter radius of a circle 5
Area = 78.500000
Perimeter = 31.400000

Here, we are making a mixed call, in the sense, we are passing the value of radius but, addresses of area and perimeter. And since we are passing the addresses, any change that we make in values stored at addresses contained in the variables a and p, would make the change effective even in main(). That is why when the control returns from the function areaperi( ) we are able to output the values of area and perimeter.

Thus, we have been able to return two values from a called function. This helps us to overcome the limitation of the return statement, which can return only one value from a function at a time.

# Functions Returning Pointers

The way functions return an int, a float, a double or any other data type, it can even return a pointer. However, to make a function return a pointer it has to be explicitly mentioned in the calling function as well as in the function definition. The following program illustrates this.