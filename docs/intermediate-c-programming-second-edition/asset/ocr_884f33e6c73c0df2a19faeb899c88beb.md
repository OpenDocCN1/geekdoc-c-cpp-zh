The program will
1. take iptr's value as an address.
2. go to that address.
3. read the value at that address.
4. assign the value to the variable at the
   left of =.

This rule is applicable if * iptr is at the right-hand side (RHS) of the assignment sign (=). This is also called dereferencing a pointer. The assignment sign = is not strictly necessary. For example, the tenth line of the code above prints 632. The emphasis on the “right-hand side” is important.

When * iptr is on the left-hand side (LHS) as shown in the eleventh line, the pointer behaves differently. The last line of code does the following:

+   1. Takes iptr's value as an address and it is A100.
+   2. Goes to that address (A100).
+   3. Modifies the value at address A100 to -84.

After the last line, the call stack is shown in Table 4.3 (b).

Pointers can be confusing because the same symbol * has different meanings. The symbol also means multiplication when it is between two numeric values (integer, float, double). Table 4.4 summarizes the different meanings:

| Example | Meaning |
| :--- | :--- |
| 1. int * ptr; | Create a pointer variable. ptr’s value is an address. An integer is stored at that address. * is after the type (int in this case) |
| 2. ptr = & val | Assign val’s address to ptr’s value. This is how to assign a valid address to ptr; note that * is not used. |
| 3. = * ptr | (right hand side of assignment, RHS) Take ptr’s value as an address and read the value at that address. = is not always necessary, for example, when printing or calling a function. |
| 4. * ptr = | (left hand side of assignment, LHS) Take ptr’s value as an address and modify the value at that address. |
| 5. 5 * 17 | Multiplication: 5 * 17 is 85. In this case, * is between two numbers. |

# 4.4 Self Test: Pointers

It is time to test your understanding of the different usages of *. Draw the call stack for the following code snippet:

```
int a = 21;
int c = 4;
int *ptr;
```