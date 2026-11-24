# Review Questions

+   14.1 Explain the role of the C preprocessor.
+   14.2 What is a macro and how is it different from a C variable name?
+   14.3 What precautions one should take when using macros with argument?
+   14.4 What are the advantages of using macro definitions in a program?
+   14.5 When does a programmer use #include directive?
+   14.6 The value of a macro name cannot be changed during the running of a program. Comment?
+   14.7 What is conditional compilation? How does it help a programmer?
+   14.8 Distinguish between #ifdef and #if directives.

14.9 Comment on the following code fragment:

```
#if 0
{
line-1;
line-2;
-
-
line-n;
}
#endif
```

+   14.10 Identify errors, if any, in the following macro definitions:
+   (a) #define until(x) while(x)
+   (b) #define ABS(x) (x > 0 ? x) : (-x)
+   (c) #ifdef(FLAG)
+      #undef FLAG
+      #endif
+   (d) #if n == 1 update(item)
+      #else print-out(item)
+      #endif
+   
+   14.11 State whether the following statements are true or false.
+   (a) The keyword #define must be written starting from the first column.
+   (b) Like other statements, a processor directive must end with a semicolon.
+   (c) All preprocessor directives begin with #.
+   (d) We cannot use a macro in the definition of another macro.
+   
+   14.12 Fill in the blanks in the following statements.
+   (a) The ________ directive discards a macro.
+   (b) The operator ________ is used to concatenate two arguments.
+   (c) The operator ________ converts its operand.
+   (d) The ________ directive causes an implementation-oriented action.
+   
+   14.13 Enumerate the differences between macro definition and parameter-oriented action.
+   14.14 In #include directives, some file names are enclosed in angle brackets while others are enclosed in double quotation marks. Why?
+   14.15 Why do we recommend the use of parentheses for formal arguments used in a macro definition? Give an example.

# Programming Exercises

+   14.1 Define a macro PRINT VALUE that can be used to print two values of arbitrary type.
+   14.2 Write a nested macro that gives the minimum of three values.
+   14.3 Define a macro with one parameter to compute the volume of a sphere. Write a program using this macro to compute the volume for spheres of radius 5, 10 and 15.
+   14.4 Define a macro that receives an array and the number of elements in the array as arguments. Write a program using this macro to print out the elements of an array.
+   14.5 Using the macro defined in the exercise 14.4, write a program to compute the sum of all elements in an array.
+   14.6 Write symbolic mnemonics for the binary arithmetic operators +, -, *, / and /. Write a short program to illustrate the use of these symbolic constants.
+   14.7 Define symbolic constants for { and } and printing a blank line. Write a small program using these constants.
+   14.8 Write a program to illustrate the use of stringizing operator.