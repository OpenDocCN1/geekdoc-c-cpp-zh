Though this approach works, it has following limitations:

+   (a) It obscures the fact that we are dealing with characteristics related to a single entity—the book.
+   
+   (b) If we wish to store more items related to a book (publisher, date of publication, etc.), we would be required to create more arrays.

These limitations can be overcome by following the second approach— using a special data type called structure. It lets us group a number of similar/dissimilar data types together. The following example illustrates the use of this data type:

```
# include <stdio.h>
int main( )
{
    struct book
    {
        char name ; float price ; int pages ;
    }
    struct book b1, b2, b3 ;
    printf( "Enter names, prices & no. of pages of 3 books\n" ) ;
    scanf( "%c %f %d", &b1.name, &b1.price, &b1.pages ) ;
    scanf( "%c %f %d", &b2.name, &b2.price, &b2.pages ) ;
    scanf( "%c %f %d", &b3.name, &b3.price, &b3.pages ) ;
    printf( "And this is what you entered\n" ) ;
    printf( "%c %f %d\n", b1.name, b1.price, b1.pages ) ;
    printf( "%c %f %d\n", b2.name, b2.price, b2.pages ) ;
    printf( "%c %f %d\n", b3.name, b3.price, b3.pages ) ;
    return 0 ;
}
```

And here is the output...

```
Enter names, prices and no. of pages of 3 books
A 100.00 354
C 256.50 682
F 233.70 512
And this is what you entered
A 100.000000 354
C 256.500000 682
F 233.700000 512
```