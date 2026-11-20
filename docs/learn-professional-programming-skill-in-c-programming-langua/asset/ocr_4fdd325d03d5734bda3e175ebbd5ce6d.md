In the above declarations of integer variables the first declaration “int x” is correct according to the C++ programming language while the second declaration “integer x” is incorrect and illegal declaration because the word integer is not the keyword of C++ programming language for integer variables declaration. Therefore, the second declaration “integer x” produces syntactical error during the compile time of the program similarly, if we change the basic rules of the C++ programming language then it also generates the syntactical errors during the compile time of the program for example, consider the following C++ statement:

```
if (a is equal to b)
cout<<"a is greater";
```

The above declaration of the “if statement” is incorrect and illegal according to the C++ programming language and it produces a syntactical error when we compile the above statement in a program.

# Run time Errors

The run time errors are detected in a program when we run our program for execution after the compilation. The run time errors are detected only if we remove all the syntactical errors from a program and we run that program for execution. The run time errors cannot be detected during the program compilation. There are many factors that are involved in the generation of run time errors. Following are some common factors that are involved in the generation of run time errors:

+   - Elimination of Driver Function
+   - Division by Zero
+   - Array out of Bound

# Elimination of Driver Function

When we skip the main( ) function from our program then it generates the run time error because the main() function is a driver function of a C++ program and the program execution always starts from the main() function. When we run a C++ program then the compiler always starts the execution of that program from the main() function. If the compiler does not find the main() function