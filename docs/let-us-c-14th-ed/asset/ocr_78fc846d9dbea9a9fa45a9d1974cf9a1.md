```
struct book
{
    char name ;
    float price ;
    int pages ;
};
struct book b[ 100 ] ;
int i ;
for ( i = 0 ; i <= 99 ; i++ )
{
    printf( "Enter name, price and pages " ) ;
    fflush( stdin ) ;
    scanf( "%c %f %d", &b[ i ].name, &b[ i ].price, &b[ i ].pages ) ;
}
for ( i = 0 ; i <= 99 ; i++ )
    printf( "%c %f %d\n", b[ i ].name, b[ i ].price, b[ i ].pages ) ;
return 0 ;
}
void linkfloat()
{
    float a = 0, *b ;
    b = &a ; /* cause emulator to be linked */
    a = *b ; /* suppress the warning - variable not used */
}
```

Now a few comments about the program:

+   (a) Notice how the array of structures is declared...

```
struct book b[ 100 ] ;
```

This provides space in memory for 100 structures of the type struct book.

+   (b) The syntax we use to reference each element of the array b is similar to the syntax used for arrays of ints and chars. For example, we refer to zeroth book's price as b[ 0 ].price. Similarly, we refer first book's pages as b[ 1 ].pages.