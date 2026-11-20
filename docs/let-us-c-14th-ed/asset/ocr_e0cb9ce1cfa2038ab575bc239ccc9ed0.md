```
};
union b data ;
```

In what different ways can the data be accessed from it? Sometimes, as a complete set of 8 bytes (data.d), sometimes as two sets of 4 bytes each (data.f[ 0 ] and data.f[ 1 ]), sometimes as four sets of 2 bytes each (data.i[ 0 ], data.i[ 1 ], data.i[ 2 ] and data.i[ 3 ]) and sometimes as 8 individual bytes (data.ch[ 0 ], data.ch[ 1 ],...data.ch[ 7 ]).

Also note that there can exist a union, each of whose elements is of different size. In such a case, the size of the union variable will be equal to the size of the longest element in the union.

# Union of Structures

Just as one structure can be nested within another, a union too can be nested in another union. Not only that, there can be a union in a structure, or a structure in a union. Here is an example of stuctures nested in a union.

```
# include <stdio.h>
int main( )
{
    struct a
    {
        int i ;
        char c[ 2 ] ;
    } ;
    struct b
    {
        int j ;
        char d[ 2 ] ;
    } ;
    union z
    {
        struct a key ;
        struct b data ;
    } ;
    union z stringe ;
    stringe.key.i = 512 ;
    stringe.data.d[ 0 ] = 0 ;
    stringe.data.d[ 1 ] = 32 ;
```