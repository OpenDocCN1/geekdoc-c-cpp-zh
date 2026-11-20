```
e2.age = e1.age ;
e2.salary = e1.salary ;
/* copying all elements at one go */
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

If all elements are to be copied copying at one shot is preferred, whereas, if we wish to copy only some of the elements, we need to take the piece-meal approach.

# Nested Structures

One structure can be nested within another structure. Using this facility, complex data types can be created. The following program shows nested structures at work:

```
#include <stdio.h>
int main( )
{
struct address
{
char phone[ 15 ] ; char city[ 25 ] ; int pin ;
};
struct emp
{
char name[ 25 ] ; struct address a ;
};
struct emp e = { "jeru", "531046", "nagpur", 10 };
printf ( "name = %s phone = %s\n", e.name, e.a.phone );
printf ( "city = %s pin = %d\n", e.a.city, e.a.pin );
return 0 ;
}
```