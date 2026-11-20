```
struct book b1 = { 'B', 130.00, 550 } ;
printf( "Address of name = %u\n", &b1.name ) ;
printf( "Address of price = %u\n", &b1.price ) ;
printf( "Address of pages = %u\n", &b1.pages ) ;
return 0 ;
}
```

Here is the output of the program...

Address of name = 65518
Address of price = 65519
Address of pages = 65523

Actually, the structure elements are stored in memory as shown in the Figure 17.1.

![](bbox=[0.25, 0.425, 0.75, 0.51])

Figure 17.1

In an array of structures, all elements of the array are stored in adjacent memory locations.

# Copying of Structure Elements

Structure elements can be copied either piece-meal or all at one shot. Both these approaches are shown in the following example:

```
# include <stdio.h>
# include <string.h>
int main( )
{
    struct employee
    {
        char name[ 10 ] ; int age ; float salary ;
    } ;
    struct employee e1 = { "Sanjay", 30, 5500.50 } ;
    struct employee e2, e3 ;
    /* piece-meal copying */
    strcpy( e2.name, e1.name ) ; /* e2.name = e1. name is wrong */
```