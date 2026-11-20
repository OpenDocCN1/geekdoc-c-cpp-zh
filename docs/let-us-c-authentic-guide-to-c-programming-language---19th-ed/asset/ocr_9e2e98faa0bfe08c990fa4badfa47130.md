Here, x and y both are global variables. Since both of them have been defined outside all the functions, both enjoy external storage class. Note the difference between the following statements:

```
extern int y ;
int y = 31 ;
```

Here the first statement is a declaration, whereas the second is the definition. When we declare a variable, no space is reserved for it, whereas when we define it, space gets reserved for it in memory. We had to declare y since it is being used in printf( ) before its definition is encountered. There was no need to declare x since it was defined before its use. Also remember that a variable can be declared several times but can be defined only once.

Another small issue—what will be the output of the following program?

```
# include <stdio.h>
int x = 10 ;
void display ( ) ;
int main( )
{
    int x = 20 ;
    printf ( "%d\n", x ) ;
    display ( ) ;
    return 0 ;
}
void display( )
{
    printf ( "%d\n", x ) ;
}
```

Here x is defined at two places, once outside main( ) and once inside it. When the control reaches printf( ) in main( ) which x gets printed? The local variable x, since it gets a preference over the global x. Hence the printf( ) outputs 20. When display( ) is called and control reaches the printf( ) there is no such conflict, since local x (with value 20) is not available here. Hence, this time, the value of the global x, i.e., 10 gets printed.