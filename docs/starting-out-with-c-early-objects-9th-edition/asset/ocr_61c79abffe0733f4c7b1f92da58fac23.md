# When to Pass Arguments by Reference and When to Pass Arguments by Value

New programmers often have a problem determining when an argument should be passed to a function by reference and when it should be passed by value. The problem is further compounded by the fact that if a value must be “sent back” to the calling function there are two ways to do it: by using a reference parameter or by using a return statement. Here are some general guidelines.

+   - When an argument is a constant, it must be passed by value. Only variables can be passed by reference.
+   - When a variable passed as an argument should not have its value changed, it should be passed by value. This protects it from being altered.
+   - When exactly one value needs to be “sent back” from a function to the calling routine, it should generally be returned with a return statement rather than through a reference parameter.
+   - When two or more variables passed as arguments to a function need to have their values changed by that function, they should be passed by reference.
+   - When a copy of an argument cannot reasonably or correctly be made, such as when the argument is a file stream object, it must be passed by reference.

Here are three common instances when reference parameters are used.

+   - When data values being input in a function need to be known by the calling function
+   - When a function must change existing values in the calling function
+   - When a file stream object is passed to a function

Program 6-25 illustrates the first two of these uses. The getNums function uses reference variables as parameters so that it can store the values it inputs into the main function’s small and big variables. The orderNums function uses reference variables as parameters so that when it swaps the two items passed to it, the values will actually be swapped in the main function.

```
Program 6-25

1 // This program illustrates two appropriate uses
2 // of passing arguments by reference.
3 #include <iostream>
4 using namespace std;
5
6 // Function prototypes
7 void getNums (int&, int&); // Uses reference parameters to input
8 // values in the function, but to actually
9 // store them in variables defined in main
10
11 void orderNums(int&, int&); // Uses reference parameters to change the
12 // values of existing values stored in main
13
```