| Character | char | 8bit—1byte |
| Integer | int | 2^n times of 8 bits |
| Real number | float | 2^n times of integers |
| Pointer | Number of storage unit | same as int |

Figure 3.25: Size pattern of data types.

**Example 3.5 Using sizeof operator to test type sizes**
We can design a program to test sizes of common types.

```c
1 //Use sizeof to test type sizes
2 #include<stdio.h>
3 int main(void)
4 {
5 printf("int size = %d\n", sizeof(int));
6 printf("short int size = %d\n", sizeof(short int));
7 printf("long int size = %d\n", sizeof(long int));
8 return 0;
9 }
```

Output:
int size = 4
short int size = 2
long int size = 4

**Explanation:** int size = 4 indicates that the size of int in the IDE in which this program is executed is 4 bytes.

# ## 3.3 Storage rules of integers

There are four integer types in C:

+   - Basic type: Keyword is int, which are the first three letters of integer.
+   - Short type: Keyword is short [int] (note that content inside square brackets can be omitted).
+   - Long type: Keyword is long [int].
+   - Unsigned type: There are three unsigned types, namely unsigned [int], unsigned short, and unsigned long. They can only be used to store unsigned integers.