To make the program general, the program itself should ask the user to supply the values of p, n and r through the keyboard during execution. This can be achieved using a function called scanf( ). It helps us receive input values them from the keyboard. This is illustrated in the program given below.

```
/* Calculation of simple interest */
/* Author Kaka Date 25/01/01 20:20 */
/* Includes complex numbers */
main( )
{
    int p, n ;
    float r, si ;
    printf ( "Enter values of p, n, r" ) ;
    scanf ( "%d %d %f", &p, &n, &r ) ;
    si = p * n * r / 100 ;
    printf ( "%f\n", si ) ;
    return 0 ;
}
```

The first printf( ) outputs the message ‘Enter values of p, n, r’ on the screen. Here we have not used any expression in printf( ) which means that using expressions in printf( ) is optional.

Note the use of ampersand (&) before the variables in the scanf( ) function. & is the ‘Address of’ operator. It gives the location number (address) used by the variable in memory. When we say &a, we are telling scanf( ) at which memory location should it store the value supplied by the user from the keyboard. The detailed working of the & operator would be taken up in Chapter 9.

Note that a blank or a tab or a new line must separate the values supplied to scanf( ). A blank is created using a spacebar, tab using the Tab key and new line using the Enter key. This is shown below.

Ex.: Three values separated by blank:

1000 5 15.5

Ex.: Three values separated by tab:

1000 5 15.5

Ex.: Three values separated by newline: