`factorial` function (see Fig. 5.7). Would anything about your interface information for `factorial` require your implementation of the function to be iterative? Would anything require the implementation to be recursive?

# 12.3 Personal Libraries: Implementation Files

implementation file containing the C source code of a library's functions and any other information needed for compilation of these functions

In Section 12.2, we saw how to create a library header file containing all the interface information needed by a program and programmer using the library. We created a header file for a planet library and studied a program that uses the #include directive in order to make this header a part of the program's code. In this section, we investigate how to create a library implementation file. The header file describes what the functions of the library do; the implementation file will show how the functions do it.

A library's implementation file is a C source file that contains both the code of all the library functions and any other information needed for compilation of these functions. The elements of an implementation file are the same as the elements of any program and have many similarities with the elements of the library's header file. These elements are:

+   1. a block comment summarizing the library's purpose
+   2. #include directives for this library's header file and for other libraries used by the functions in this library
+   3. #define directives naming constant macros used only inside this library
+   4. type definitions used only inside this library
+   5. function definitions including the usual comments

It may seem odd that we #include the header file for the library we are implementing since the prototypes found in it are redundant. We do this to make maintenance and modification of the library more straightforward. Alternatively, we could simply restore the constant macro and type definitions from the header file in the implementation file. However, then a modification of one of these definitions would require changes in two files: Using the header file #include as shown, we will simply modify the header file; when the implementation file is recompiled, the change will be taken into account. Figure 12.4 shows an implementation file that may be associated with the header file planet.h.

# Using a Personal Library

To use a personal library, one must complete these steps:

# Creation

+   C1 Create a header file containing the interface information for a program needing the library.
+   C2 Create an implementation file containing the code of the library functions and other details of the implementation that are hidden from the user program.