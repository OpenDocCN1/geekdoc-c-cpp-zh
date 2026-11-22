# # FUNCTION IN C++

# ## 5.1 INTRODUCTION

A function is a self contained block of code written once for a particular purpose but can be used again and again. A function is a basic entity for C programming language. Even the execution of our program starts from main function. They are the basic building blocks for modular programming.

Depending upon parameters and return type (discussed later) functions are classified into four categories :

+   (1) No return type and no arguments/parameters.
+   (2) No returns type but arguments/parameters.
+   (3) Return type but no arguments/parameters.
+   (4) Return type with arguments/parameters.

There are numbers of functions which we have used so far like strlen(), strcpy(), exit() etc. All these functions are library functions or built-in functions i.e., they are already there in the C++ programming language and we can use them in our programs. Again each of these function belong to one of the categories given below. The limitations of these functions are that their code cannot be known, we can simply use them, and no modification can be done.

All the built-in functions have their prototype or declaration stored in their respective header files. For example, function declaration of strlen and strcpy is stored in header file string.h. The definitions of all the functions i.e., the actual code (what they do) is stored in compiled form in .obj files and are linked to the program during compilation and linking. The compiled code is stored in .obj files. Thus, we can simply use the built-in functions in our program but we cannot modify them as their code is not available to the programmer.

We can write our own functions depending upon requirements and all those functions will be called user-defined functions as they are defined by the user and be put in any of the categories given above.

One important point to note here is that main() is not a library function. It is simply a restriction from C++ compiler that we have to use this function for our programming as