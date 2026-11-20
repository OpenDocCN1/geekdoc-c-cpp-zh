# Modifying Value through Pointer:

The value of number is modified indirectly through the pointer by assigning a new value using *ptr = 99;.

Pointers are fundamental in C and are widely used for tasks like dynamic memory allocation, array manipulation, and efficient function parameter passing. They provide a way to directly interact with the memory of a program, offering greater control and flexibility. However, improper use of pointers can lead to memory-related issues, such as segmentation faults, so it's essential to use them carefully and responsibly.

# C Functions

Functions in C are blocks of code that perform a specific task, and they are a fundamental building block of modular and organized programming.

+   1.Definition:
+   A function in C is a named block of code that performs a specific task or set of tasks.
+   Functions allow breaking down a program into smaller, manageable units, promoting code reusability and maintainability.
+   
+   2.Function Declaration:
+   Functions are declared with a signature that includes the return type, name, and parameters (if any).
+   Example: int add(int a, int b); declares a function named add that takes two integer parameters and returns an integer.
+   
+   3.Function Definition:
+   The body of the function contains the actual implementation of the code. It is enclosed in curly braces {}.
+   Example:
+   int add(int a, int b) { return a + b; }
+   
+   4.Function Call:
+   To execute a function, it must be called from another part of the program.
+   Example: int result = add(5, 3); calls the add function with arguments 5 and 3 and stores the result in the variable result.
+   
+   5.Return Type: