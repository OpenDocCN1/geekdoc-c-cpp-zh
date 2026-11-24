As we have seen, it is not possible to return more than one value (without making the use of structures) by making use of the return statement. However, it is possible to indirectly return more than one value to the calling function. This indirect method of returning more than one value to the calling function is discussed in the next section.

Forward Reference: Structures (Chapter 9).

# 5.3.1.1.3.4 Function with Inputs and Outputs

More than one value can be indirectly returned to the calling function by making the use of pointers. In fact, the pointers can also be used to pass arguments to a function. Depending upon whether the values or addresses (i.e. pointers) are passed as arguments to a function, the argument passing methods in C language are classified as:

+   1. Pass by value
+   2. Pass by address

# 5.3.1.1.3.4.1 Passing Arguments by Value

The method of passing arguments by value is also known as call by value. In this method, the values of actual arguments are copied to the formal parameters of the function. If the arguments are passed by value, the changes made in the values of formal parameters inside the called function are not reflected back to the calling function. The code snippet listed in Program 5-11 illustrates this concept.

| Line | Code | Diagram | Output window |
| :--- | :--- | :--- | :--- |
| 1 | //Use of pass by value in swap function | | Before swap values are 10 20 |
| 2 | #include<stdio.h> | | In swap function values are 20 10 |
| 3 | #include <stdlib.h> | | After swap values are 10 20 |
| 4 | void swap(int,int); | main function actual arguments | Remarks: |
| 5 | //Function definitions | 10 | • On the execution of the function call, i.e. swap(a,b), the values of actual arguments a and b are copied into the formal parameters x and y |
| 6 | void main() | 20 | • Formal parameters are allocated at separate memory locations |
| 7 | { | 2234 | • A change made in the formal parameters is independent of the actual arguments |
| 8 | int a=10,b=20; | swap function formal parameters | • On returning from the called function, the formal parameters are destroyed and the access to the actual arguments gives values that are unchanged |
| 9 | printf("Before swap values are %d %d\n",a,b); | x | |
| 10 | swap(a,b); | 10 | |
| 11 | printf("After swap values are %d %d\n",a,b); | y | |
| 12 | } | 4022 | |
| 13 | void swap(int x, int y) | After execution of | |
| 14 | { | x**y; | |
| 15 | x=x+y; | y**x; | |
| 16 | y=x-y; | x**y; | |
| 17 | x=x-y; | x | y |
| 18 | printf("In swap function values are %d %d\n",x,y); | 20 | 10 |
| 19 | } | 4022 | 4024 |

Program 5-11 | A program that illustrates pass by value