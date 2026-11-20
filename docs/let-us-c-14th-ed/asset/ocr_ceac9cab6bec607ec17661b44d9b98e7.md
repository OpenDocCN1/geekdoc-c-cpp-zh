values of a, b and c are received in main( ), then we must pass on these values to calsum( ), and once calsum( ) calculates the sum, we must return it from calsum( ) back to main( ).

```
/* Sending and receiving values between functions */
# include <stdio.h>
int calsum ( int x, int y, int z );
int main( )
{
    int a, b, c, sum ;
    printf ( "Enter any three numbers " ) ;
    scanf ( "%d %d %d", &a, &b, &c ) ;
    sum = calsum ( a, b, c ) ;
    printf ( "Sum = %d\n", sum ) ;
    return 0 ;
}
int calsum ( int x, int y, int z )
{
    int d ;
    d = x + y + z ;
    return ( d ) ;
}
```

And here is the output...

```
Enter any three numbers 10 20 30
Sum = 60
```

There are a number of things to note about this program:

+   (a) In this program, from the function main( ), the values of a, b and c are passed on to the function calsum( ), by making a call to the function calsum( ) and mentioning a, b and c in the parentheses:

```
sum = calsum ( a, b, c );
```

In the calsum( ) function these values get collected in three variables x, y and z:

```
int calsum ( int x, int y, int z )
```