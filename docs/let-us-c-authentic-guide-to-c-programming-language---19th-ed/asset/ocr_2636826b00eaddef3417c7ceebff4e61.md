```
{
    void ( *s ) ( );
    s = show ;
    ( *s ) ( ) ;
    s();
    return 0 ;
}
void show( )
{
    printf( "don't show off. It won't pay in the long run\n" ) ;
}
```

```
(c) # include <stdio.h>
void show ( int, float ) ;
int main( )
{
    void ( *s ) ( int, float ) ;
    s = show ;
    ( *s ) ( 10, 3.14 ) ;
    return 0 ;
}
void show ( int i, float f )
{
    printf( "%d %f\n", i, f ) ;
}
```

# [C] Attempt the following questions:

+   (a) Write a program, which stores information about a date in a structure containing three members—day, month and year. Using bit fields, the day number should get stored in first 5 bits of day, the month number in 4 bits of month and year in 12 bits of year. Write a program to read date of joining of 10 employees and display them in ascending order of year.

+   (b) Write a program to read and store information about insurance policy holder. The information contains details like gender, whether the holder is minor/major, policy name and duration of the policy. Make use of bit-fields to store this information.