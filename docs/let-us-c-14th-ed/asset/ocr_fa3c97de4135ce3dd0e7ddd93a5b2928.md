```
int main()
{
    int a[] = { 10, 20, 30, 40, 50 };
    int j;
    j = a; /* store the address of zeroth element */
    j = j + 3;
    printf ( "%d\n" * j ) ;
    return 0;
}
```

```
(d) #include <stdio.h>
int main()
{
    float a[] = { 13.24, 1.5, 1.5, 5.4, 3.5 };
    float *j;
    j = a;
    j = j + 4;
    printf ( "%d %d %d\n", *j, a[ 4 ] );
    return 0;
}
```

```
(e) #include <stdio.h>
int main()
{
    int max = 5;
    float arr[ max ];
    for ( i = 0; i < max; i++ )
    scanf ( "%f", &arr[ i ] );
    return 0;
}
```

# [G] Answer the following:

(a) What will happen if you try to put so many values into an array when you initialize it that the size of the array is exceeded?

+   1. Nothing
+   2. Possible system malfunction
+   3. Error message from the compiler
+   4. Other data may be overwritten

(b) In an array int arr [ 12 ] the word arr represents the a_______ of the array.