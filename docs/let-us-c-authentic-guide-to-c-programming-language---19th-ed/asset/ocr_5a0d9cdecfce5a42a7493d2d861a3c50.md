```
};
typedef struct employee EMP;
EMP e1, e2;
```

Thus, by reducing the length and apparent complexity of data types, **typedef** can help to clarify source listing and save time and energy spent in understanding a program.

The above **typedef** can also be written as

```
typedef struct employee
{
 char name[ 30 ]; int age; float bs;
} EMP;
EMP e1, e2;
```

**typedef** can also be used to rename pointer data types as shown below.

```
struct employee
{
 char name[ 30 ]; int age; float bs;
}
typedef struct employee * PEMP;
PEMP p;
p -> age = 32;
```

# Typecasting

Sometimes we are required to force the compiler to explicitly convert the value of an expression to a particular data type. This would be clear from the following example:

```
# include <stdio.h>
int main( )
{
 float a, b;
 int x = 6, y = 4;
 a = x / y;
 printf( "Value of a = %f\n", a );
 b = ( float ) x / y;
 printf( "Value of b = %f\n", b );
 return 0;
}
```