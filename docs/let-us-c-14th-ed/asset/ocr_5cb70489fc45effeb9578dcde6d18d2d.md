It is not necessary to copy the structure elements piece-meal. Obviously, programmers prefer assignment to piece-meal copying. This is shown in the following example:

```
# include <stdio.h>
# include <string.h>
int main( )
{
    struct employee
    {
        char name[ 10 ] ;
        int age ;
        float salary ;
    };
    struct employee e1 = { "Sanjay", 30, 5500.50 } ;
    struct employee e2, e3 ;
    /* piece-meal copying */
    strcpy ( e2.name, e1.name ) ;
    /* e2.name = e1. name is wrong */
    e2.age = e1.age ;
    e2.salary = e1.salary ;
    /* copying all elements at one go */
    e3 = e2 ;
    printf ( "%s %d %f\n", e1.name, e1.age, e1.salary ) ;
    printf ( "%s %d %f\n", e2.name, e2.age, e2.salary ) ;
    printf ( "%s %d %f\n", e3.name, e3.age, e3.salary ) ;
    return 0 ;
}
```

The output of the program would be...

```
Sanjay 30 5500.500000
Sanjay 30 5500.500000
Sanjay 30 5500.500000
```

Ability to copy the contents of all structure elements of one variable into the corresponding elements of another structure variable is rather surprising, since C does not allow assigning the contents of one array to another just by equating the two. As we saw earlier,