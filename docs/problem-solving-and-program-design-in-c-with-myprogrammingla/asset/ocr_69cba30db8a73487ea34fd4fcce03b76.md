# # EXERCISES FOR SECTION 12.1

# ## Self-Check

+   1. Describe how each of the following encapsulated objects allows the user to focus on *what* the object does with little or no concern for *how* it does it:
+   microwave oven television set calculator

# ## 12.2 Personal Libraries: Header Files

We have seen how the availability of C's standard libraries simplifies program development. However, the standard libraries are not extensive enough to handle every programming need. Often we write a function that would be useful in a context other than the one for which it was originally written. Copying the code of functions into other programs to allow reuse is possible but cumbersome, especially when compared to the way we get access to standard libraries. In fact, one can use the C preprocessor directive #include to make available personal libraries as well. Since C permits source code files to be compiled separately and then linked prior to loading and execution, we can provide our personal libraries as object files; programs using our personal libraries need not first compile the functions in them. If we take another look at a diagram first presented in Chapter 1 and now repeated in Fig. 12.1, we are in a better position to understand the rectangle and arrow that are in color. Until now, the "other object files" that have been linked to our code have been the standard C libraries. When we learn to make our own library files, these files can also be provided to the linker as part of preparing our program for execution.

# ### Header Files

header file text file containing the interface information about a library needed by a compiler to translate a program to machine code that uses the library or by a person to understand and use the library

To create a personal library, we must first make a header file—a text file containing all the information about a library needed by the compiler when compiling a program that uses the facilities defined in the library. Precisely this type of data is found in system header files such as stdio.h, math.h, and string.h. The form we recommend for a header file also provides all the information that a user of the library needs. Typical contents of a header file include:

+   1. a block comment summarizing the library's purpose
+   2. #define directives naming constant macros
+   3. type definitions
+   4. block comments stating the purpose of each library function and declarations of the form

```
extern prototype
```