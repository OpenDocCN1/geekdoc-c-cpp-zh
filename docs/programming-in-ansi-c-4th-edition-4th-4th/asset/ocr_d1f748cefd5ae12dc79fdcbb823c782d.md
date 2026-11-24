This statement puts the value of 25 at the memory location whose address is the value of ptr. We know that the value of ptr is the address of x and therefore, the old value of x is replaced by 25. This, in effect, is equivalent to assigning 25 to x. This shows how we can change the value of a variable indirectly using a pointer and the indirection operator.

![](bbox=[0.09, 0.17, 0.42, 0.58])

# 11.7 CHAIN OF POINTERS

It is possible to make a pointer to point to another pointer, thus creating a chain of pointers as shown.

![](bbox=[0.16, 0.74, 0.36, 0.79])

Here, the pointer variable p2 contains the address of the pointer variable p1, which points to the location that contains the desired value. This is known as multiple indirections. A variable that is a pointer to a pointer must be declared using additional indirection operator symbols in front of the name. Example: int **p2;

This declaration tells the compiler that p2 is a pointer to a pointer of int type. Remember, the pointer p2 is not a pointer to an integer, but rather a pointer to an integer pointer. We can access the target value indirectly pointed to by pointer to a pointer by applying the indirection operator twice. Consider the following code:

```
main( )
{
    int x, *p1, **p2;
    x = 100;
    p1 = &x;    /* address of x */
    p2 = &p1;   /* address of p1 */
    printf("%d", **p2);
}
```

This code will display the value 100. Here, p1 is declared as a pointer to an integer and p2 as a pointer to a pointer to an integer.

# 11.8 POINTER EXPRESSIONS

Like other variables, pointer variables can be used in expressions. For example, if p1 and p2 are properly declared and initialized pointers, then the following statements are valid.

```
y = *p1 + *p2;    same as (*p1) + (*p2)
sum = sum + *p1;
z = 5 - *p2++/*p1;   same as (5 - (*p2)) / (*p1)
*p2 = *p2 + 10;
```

Note that there is a blank space between / and * in the item 3 above. The following is wrong. z = 5 - *p2 / *p1; The symbol /* is considered as the beginning of a comment and therefore the statement fails.

C allows us to add integers or to subtract integers from pointers, as well as to subtract one pointer from another. p1 + 4, p2-2 and p1 - p2 are all allowed. If p1 and p2 are both pointers to the same array, then p2 - p1 gives the number of elements between p1 and p2.

We may also use short-hand operators with the pointers.

```
p1++;
p2++;
sum += *p2;
```

In addition to arithmetic operations discussed above, pointers can also be compared using relational operators. The expressions such as p1 > p2, p1 == p2, and p1 != p2 are allowed. However, any comparison of pointers that refer to separate and unrelated variables makes no sense. Comparisons can be used meaningfully in handling arrays and strings.

We may not use pointers in division or multiplication. For example expressions such as p1 / p2 or p1 * p2 or p1 / 3 are not allowed. Similarly, two pointers cannot be added. That is, p1 + p2 is illegal.

# Example 11.3 Write a program to illustrate the use of pointers in arithmetic operations.

The program in Fig.11.7 shows how the pointer variables can be directly used in expressions. It also illustrates the order of evaluation of expressions. For example, the expression