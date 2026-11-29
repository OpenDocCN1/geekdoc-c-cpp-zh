| 2 4 3 6 | 1 6 7 9 | 8 2 1 1 | 2 3 7 3 | 1 6 2 4 | 0 7 9 5 |
|---|---|---|---|---|---|
| 200 | 208 | 216 | 224 | 232 | 240 |

Figure 2.24

Here t[][][] has been declared as a three-dimensional array. A 3-D array can be considered as a collection of a number of 2-D arrays. Thus, the first expression in the printf( ), t[2][1][1] refers to the element in 1st row, 3rd column of the 2nd 2-D array. This turns out to be 5, which is printed through printf( ).

The next expression in printf( ) is a little complicated. Since the only thing that the compiler needs to remember about the three 2-D arrays are their base addresses, these addresses are stored in t[0], t[1] and t[2]. Therefore, the expression t[2][1] would give the address of the first row of the second 2-D array. Referring to the figure, this address turns out to be 240. To this address if we add 3, we would get the address of the third integer from this address. This address would be 246. Naturally, the value at this address (i.e. 5) can be obtained through the expression *( t[2][1] + 3 ). But t[2][1] itself can be expressed as *( t + 2 ). And in this expression t[2] can be expressed as *( *( t + 2 ) + 1 ). Thus the expression *( t[2][1] + 3 ) can be expressed as *( *( *( t + 2 ) + 1 ) + 3 ).

+   [B] Answer the following:
+   
+   (1) For the following statements would arr[3] and ptr[3] fetch the same character? <Yes/No>:
+   
+   ```c
+   char arr[] = "Surprised";
+   char *ptr = "Surprised";
+   ```

Explanation

Yes

+   (2) For the statements in (1) does the compiler fetch the character arr[3] and ptr[3] in the same manner?

Explanation

No. For arr[3] the compiler generates code to start at location arr, move three past it, and fetch the character there. When it sees the expression ptr[3] it generates the code to start at location stored in ptr, add three to the pointer, and finally fetch the character pointed to.

In other words, arr[3] is three places past the object named arr, whereas ptr[3] is three places past the object pointed to by ptr.

+   (3) Can you combine the following two statements into one?

```
```c
char *p ;
p = malloc ( 100 ) ;
```
```

Explanation

char *p = malloc( 100 )

+   (4) Does mentioning the array name gives the base address in all the contexts?

Explanation