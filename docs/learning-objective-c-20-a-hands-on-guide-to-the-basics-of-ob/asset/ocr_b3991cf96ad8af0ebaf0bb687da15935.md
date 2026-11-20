+   There are three places that the compiler can place variables: on the stack, in part of the data segment, and in the heap.

+   Variables declared inside a function are *automatic variables*. Automatic variables are created on the stack when the function is called. The compiler does not initialize automatic variables and they are only valid for the scope of the function in which they are declared.

+   Variables declared outside the scope of any function are called *external variables*. External variables are created in the data segment at compile time and are initialized to zero (unless you provide an explicit initialization). They persist for the life of the program.

+   Objective-C provides the following keywords that modify variable declarations: *auto*, *static*, *extern*, *register*, *const*, and *volatile*.

+   You can request additional memory while your program is running using the function *malloc*. Memory obtained with *malloc* comes from the heap.

+   When you are finished with memory that you obtained with *malloc*, you must return it to the heap using the function *free*.

This chapter concludes the rapid review of the non-object part of Objective-C. In the next chapter, the book moves on to objects with an introduction to object-oriented programming and the basics of the object part of Objective-C.

# Exercises

+   1. Write a small program that declares an external variable and also calls a function that declares and uses an automatic variable. (It is not important what the function does for this exercise. You can just declare and initialize a local variable and then log the value of both variables with a *printf* statement.) Build the program and then run it in gdb. Set a break point inside the function. When you reach the break point, look at the addresses of both the automatic and the external variable. You can show the address of a variable by typing:
+   `p variableName`
+   at the gdb prompt. Do the results agree with what you learned in this chapter?

+   2. Modify your program from Exercise 1 by adding a second function that also declares an automatic variable. Modify the original function so that it calls the new function. Verify that the stack does grow toward lower addresses: Set a break point and stop inside the new function. Show the address of the new function's automatic variable. Then type:
+   `up 1`
+   at the gdb prompt. This will move gdb's attention to the previous stack frame so you can display the address of the calling function's automatic variable.