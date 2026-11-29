The output of the above program would be:

+   Address of i = 6485
+   Address of i = 6485
+   Address of j = 3276
+   Value of j = 6485
+   Value of i = 3
+   Value of i = 3

Work through the above program carefully, taking help of the memory locations of i and j shown earlier. This program summarises everything we have discussed so far. If you don't understand the program's output, or the meaning of the expressions &i, &j, *j and *( &i ), re-read the last few pages. Everything we say about pointers from here onwards will depend on your understanding of these expressions thoroughly.

Look at the following declarations,

```
int *alpha ;
char *ch ;
float *s ;
```

Here, alpha, ch and s are declared as pointer variables, i.e. variables capable of holding addresses. Remember that, addresses (location nos.) are always going to be whole numbers, therefore pointers always contain whole numbers. Now we can put these two facts together and say—pointers are variables that contain addresses, and since addresses are always whole numbers, pointers would always contain whole numbers.

The declaration float *s does not mean that s is going to contain a floating-point value. What it means is, s is going to contain the address of a floating-point value. Similarly, char *ch means that ch is going to contain the address of a char value. Or in other words, the value at address stored in ch is going to be a char. The

concept of pointer can be further extended. Pointer we know is a variable, which contains address of another variable. Now this variable itself could be another pointer. Thus, we now have a pointer, which contains another pointer's address. The following example should make this point clear.

```
/* Program 4 */
main()
{
    int i = 3 ;
    int *j ;
    int **k ;

    j = &i ;
    k = &j ;

    printf ( "nAddress of i = %u", &i ) ;
    printf ( "nAddress of i = %u", j ) ;
    printf ( "nAddress of i = %u", *k ) ;
    printf ( "nAddress of j = %u", &j ) ;
    printf ( "nAddress of j = %u", k ) ;
    printf ( "nAddress of k = %u", &k ) ;

    printf ( "nValue of j = %u", j ) ;
    printf ( "nValue of k = %u", k ) ;
    printf ( "nValue of i = %d", i ) ;
    printf ( "nValue of i = %d", *( &i ) ) ;
    printf ( "nValue of i = %d", *j ) ;
    printf ( "nValue of i = %d", **k ) ;
}
```

The output of the above program would be:

+   Address of i = 6485
+   Address of i = 6485
+   Address of i = 6485
+   Address of j = 3276