```
```c
(2) main()
{
    float a[] = { 13.24, 1.5, 1.5, 5.4, 3.5 };
    float *t, *k;
    j = a;
    k = a + 4;
    j = j * 2;
    k = k / 2;
    printf( "\n%f %f", *j, *k );
}
```
```

Output

Error message: Illegal use of pointer in function main

Explanation

j and k have been declared as pointer variables, which would contain the addresses of floats. In other words, j and k are float pointers. To begin with, the base address of the array a[ ] is stored in j. The next statement is perfectly acceptable; the address of the 4th float from the base address is stored in k. The next two statements are erroneous. This is because the only operations that can be performed on pointers are addition and subtraction. Multiplication or division of a pointer is not allowed. Hence the error message.

```
```c
(3) main()
{
    int n[25] ;
    n[0] = 100 ;
    n[24] = 200 ;
    printf( "\n%d %d", *n, *( n + 24 ) + *( n + 0 ) ) ;
}
```
```

Output

100 300

Explanation

n[ ] has been declared as an array capable of holding 25 elements numbered from 0 to 24. Then 100 and 200 are assigned to n[0] and n[24] respectively. Then comes the most important point—the printf( ) statement. Whenever we mention the name of the array, we get its base address (i.e. address of the zeroth element of the array). Thus, *n would give the value at this base address, which in this case is 100. This is then printed out. Look at the next expression,

*( n + 24 ) + *( n + 0 )

n gives the address of the zeroth element, n + 1 gives the address of the next element of the array, and so on. Thus, n + 24 would give the address of the last element of the array, and therefore *( n + 24 ) would give the value at this address, which is 200 in our case. Similarly, *( n + 0 ) would give 100 and the addition of the two would result into 300, which is outputted next.

```
```c
(4) main()
{
    int b[] = { 10, 20, 30, 40, 50 } ;
    int i, *k ;
    k = &b[4] - 4 ;
    for ( i = 0 ; i <= 4 ; i++ )
    {
        printf ( "%d ", *k ) ;
        k++ ;
    }
}
```
```