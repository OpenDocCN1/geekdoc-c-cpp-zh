| var2 | a | | b | | c | | d |
|---|---|---|---|---|---|---|---|---|
| | A | 1010 | 2 | | B | 0001 | 2.5 |
| 4000 | 4001 | 4002 | 4003 | 4004 | 4005 | 4006 | 4007 | 4008 | 4009 | 4010 | 4011 |

# Program 9-11 | A program to illustrate that the application of the equality operator on the structure objects is not allowed

The important points about the application of an equality operator on the objects of a structure type are as follows:

+   1. Unlike arrays, the members of a structure object may not be stored in contiguous memory locations. If the members of a structure object are machine-word boundary aligned, there may be some holes in the structure. These holes are filled with padding, which is random and undefined. As given in Program 9-11, although the values of all the members of both the structure variables are equal, the structures are not equal because the holes do not contain identical padding.
+   2. Due to the structure padding, the operation of the equality operator on structures is restricted and this is a general rule. Even if byte alignment is used for storing members of a structure object, in which there are no holes between the structure members, the use of the equality operator on structure objects leads to a compilation error.

![](bbox=[0.07, 0.52, 0.93, 0.56])

+   3. For similar reasons, the application of relational operators like >, =, < and <= is not allowed on structures.
+   4. Whether two structure objects are equal or not can be determined by comparing all the members of the structure objects separately. The piece of code in Program 9-12 checks the equality of two structure objects.

| Line | Prog 9-12.c | Output window (MS-VC++ 6.0) |
|---|---|---|
| 1 | //Equality operator and structures | Checking equality of structure objects: |
| 2 | #include<stdio.h> | Structure variables are equal |
| 3 | struct pad | Structure constants are unequal |
| 4 | { | Remarks: |
| 5 | char a; | • The equality of structure objects can be checked by equating every member of the structure object |
| 6 | int b; | • Specify different initializers in the initialization list of the structure variable var2 and then re-execute the code |
| 7 | float c; | |
| 8 | }; | |
| 9 | main() | |
| 10 | { | |
| 11 | struct pad var1={*'K', 2.25}, var2={*'K', 2.25}; | |
| 12 | const struct pad var3={*'B',3.55}, var4={*'C',7.95}; | |
| 13 | printf("Checking equality of structure objects:\n"); | |
| 14 | if(var1.a==var2.a && var1.b==var2.b && var1.c==var2.c) | |
| 15 | printf("Structure variables are equal\n"); | |