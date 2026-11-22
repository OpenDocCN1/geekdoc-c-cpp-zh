+   4. How does the C compiler know whether to look for an included file in the system directory or in the macro's directory?
+   5. Compare the execution of the macro call
+   `MAC(a, b)`
+   to the execution of an analogous function call
+   `mac(a, b)`
+   Which of the following two calls is sure to be valid and why?
+   `mac(++a, b) or MAC(++a, b)`
+   6. When you write the body of a macro definition, where should you use parentheses?
+   7. What are C's five storage classes? What are the default storage classes for variables declared in each of the following environments?
+   declared at the top level
+   declared as function parameters
+   declared as local variables of a function
+   8. What is the purpose of storage class `register`?
+   9. Discuss this statement: If a program has five functions that manipulate an array of data values, it makes more sense to declare this array at the program's top level so that each function does not need to have an array parameter.
+   10. Why is the argument value 1 used much more often than the argument value 0 in calls to the `exit` function?
+   11. Describe the purpose of the `defined` operator.
+   12. If we wish to pass command line arguments using the main program, how many parameters have to be passed in the main function and which are they?

# Programming Projects

+   1. Create a library that defines a structure type `high_precision_t` to represent a number with 20 decimal digits of precision. Include a 20-element integer array, a single integer to represent the position of the decimal point, and an integer or character to represent the sign. For example, the value -8.127 might be stored as

| .digits | 8 | 1 | 2 | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| .decept | 1 | | | | | | | | | | | | | | | | | | | |
| .sign | -1 | | | | | | | | | | | | | | | | | | | |