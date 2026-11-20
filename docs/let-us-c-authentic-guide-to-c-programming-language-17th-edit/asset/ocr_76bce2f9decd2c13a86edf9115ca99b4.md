And here is the output...

```
name = jeru phone = 531046
city = nagpur pin = 10
```

Notice the method used to access the element of a structure that is part of another structure. For this, the dot operator is used twice, as in the expression, e.a.pin or e.a.city.

Nested structures can be surprisingly self-descriptive, for example:

```
maruti.engine.bolt.large.qty
```

This clearly signifies that we are referring to the quantity of large sized bolts that fits on an engine of a maruti car.

# Passing Structure Elements / Structure Variables

We may either pass individual structure elements or the entire structure variable to a function as shown in the following program:

```
/* Passing individual structure elements */
# include <stdio.h>
struct book
{
    char name[ 25 ] ; char author[ 25 ] ; int pages ;
};
void display1 ( char * , char * , int ) ;
void display2 ( struct book ) ;
void display3 ( struct book * ) ;
int main( )
{
    struct book b1 = { "Let us C", "YPK", 643 } ;
    display1 ( b1.name, b1.author, b1.pages ) ;
    display2 ( b1 ) ;
    display3 ( &b1 ) ;
    return 0 ;
}
void display1 ( char *n, char *a, int pg )
{
    printf ( "%s %s %d\n", n, a, pg ) ;
}
void display2 ( struct book b )
```