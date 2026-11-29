Figure 2.8 shows the contents and the arrangement of the array of pointers in memory. As you can observe, arr contains addresses of isolated int variables i, j, k and l. The for loop in the program picks up the addresses present in arr and prints the values present at these addresses.

An array of pointers can even contain the addresses of other arrays. The following program would justify this.

```
```c
/* Program 31 */
main( )
{
    static int arr[ ] = { 0, 1, 2, 3, 4 } ;
    static int *p[ ] = { arr + 1, arr + 2, arr + 3, arr + 4 } ;
    printf ( "\n%u %u %u", p, *p, ( *p ) ) ;
}
```
```

I would leave it for you to figure out the output of this program. An array of pointers is very popularly used for storing several strings in memory, as you would see in the next chapter.

# Dynamic Memory Allocation

Consider the array declaration,

```
int marks[100] ;
```

Such a declaration would typically be used if 100 student's marks were to be stored in memory. The moment we make this declaration 200 bytes are reserved in memory for storing 100 integers in it. However, it may so happen that when we actually run the program we might be interested in storing only 60 student's marks. Even in this case 200 bytes would get reserved in memory, which would result in wastage of memory.

Other way round there always exists a possibility that when you run the program you need to store more than 100 student's marks. In this case the array would fall short in size. Moreover, there is no way to increase or decrease the array size during execution of the program. In other words, when we use arrays static memory allocation takes place. What if we want to allocate memory only at the time of execution? This is done using standard library functions malloc( ) and calloc( ). Since these functions allocate memory on the fly (during execution) they are often known as "Dynamic memory allocation functions". Let us now see a program, which uses the concept of dynamic memory allocation.

```
```c
/* Program 32 */
#include "alloc.h"
main( )
{
    int n, avg, i, *p, sum = 0 ;
    printf ( "\nEnter the number of students " ) ;
    scanf ( "%d", &n ) ;
    p = ( int * ) malloc ( n * 2 ) ;
    if ( p == NULL )
    {
        printf ( "\nMemory allocation unsuccessful" ) ;
        exit( ) ;
    }
    for ( i = 0 ; i < n ; i++ )
        scanf ( "%d", ( p + i ) ) ;
    for ( i = 0 ; i < n ; i++ )
        sum = sum + *( p + i ) ;
    avg = sum / n ;
    printf ( "Average marks =%d", avg ) ;
}
```
```