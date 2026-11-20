```
} }
```

Here, we are making use of the fact that once a case is satisfied; the control simply falls through the switch till it doesn't encounter a break statement. That is why if an alphabet a is entered, the case 'a' is satisfied and since there are no statements to be executed in this case, the control automatically reaches the next case, i.e., case 'A' and executes all the statements in this case.

+   (d) Even if there are multiple statements to be executed in each case, there is no need to enclose them within a pair of braces (unlike if and else).

+   (e) Every statement in a switch must belong to some case or the other. If a statement doesn't belong to any case, the compiler won't report an error. However, the statement would never get executed. For example, in the following program, the printf( ) never goes to work:

```
# include <stdio.h>
int main( )
{
    int i, j ;
    printf( "Enter value of i" ) ;
    scanf( "%d", &i ) ;
    switch ( i )
    {
        printf( "Hello\n" ) ;
        case 1 :
            j = 10 ;
            break ;
        case 2 :
            j = 20 ;
            break ;
    }
    return 0 ;
}
```