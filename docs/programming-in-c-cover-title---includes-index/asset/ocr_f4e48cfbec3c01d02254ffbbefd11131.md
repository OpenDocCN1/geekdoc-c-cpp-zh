| | | |
|---|---|---|
| | | • Hence, the value of member a becomes 44 (i.e. 00101100 in binary number system) |
| | | • After trace step 7, when the value 'A' i.e. 65 is placed in the member a, the lower order byte of the member b is modified and becomes 65 |
| | | • Hence, the value of the entire member b comes out to be 65+256=321 |

Program 9-30 | A program illustrating that accessing only the last assigned member gives a meaningful result

One of the potential pitfalls in using the unions is the possibility of accidentally retrieving the value currently stored in the union through an inappropriate member. For example, in Program 9-30, if the last assignment is to the member a and the programmer accidentally retrieves the value of the member b, the result will be a garbage value.

3. Operations on union objects: All the operations on union objects are applied in the same way as they are applied on the structure objects. For example, the members of a union object can be accessed in the same way as the members of a structure object can be assessed, i.e. by using a member access operator.

Similar to structures, the following operations are feasible on unions:

+   a. Assigning a union object to a union variable of the same type.
+   b. Passing a union object or a pointer to a union object as a function argument.
+   c. Returning a union object from a function, etc.

# 9.9 Practical Application of Unions

In the previous chapters, you have used printf, scanf, getch and other library functions a number of times. These library functions perform rudimentary operations like printing an output on the screen, reading input from the keyboard, etc. In other words, these functions interact with the hardware of the machine. However, if you want to delve deeper into the technical details of how these functions interact with the hardware, you will come to know that these functions do not have any direct interaction with the hardware. The process through which the library functions interact with the hardware of the machine is shown in Figure 9.5.