+   - Variables with automatic storage duration include: local variables declared in functions, function parameters and local variables or function parameters declared with register (p. 225). Such variables are created when program execution enters the block in which they're defined, exist while the block is active and are destroyed when the program exits the block.
+   - Keywords extern (p. 225) and static declare identifiers for variables of the static storage duration (p. 225) for functions. Static-storage-duration variables exist from the point at which the program begins execution until the program terminates.
+   - A static-storage-duration variable's storage is allocated when the program begins execution. Such a variable is initialized once when its declaration is encountered. For functions, the name of the function exists when the program begins execution as for all other functions.
+   - External identifiers (such as global variables) and local variables declared with the storage class-specifier static have static storage duration (p. 225).
+   - Global variables (p. 227) declarations are placed outside any class or function definition. Global variables retain their values throughout the program's execution. Global variables and functions can be referenced by any function that follows their declarations or definitions.
+   - Unlike automatic variables, static local variables retain their values when the function in which they're declared returns to its caller.

# Section 6.11 Scope Rules

+   - An identifier declared outside any function or class has global namespace scope (p. 228).
+   - Identifiers declared inside a block have block scope (p. 228), which begins at the identifier's declaration and ends at the terminating right brace (}) of the block in which the identifier is declared.
+   - Labels are the only identifiers with function scope (p. 228). Labels can be used anywhere in the function in which they appear, but cannot be referenced outside the function body.
+   - An identifier declared outside any function or class has global namespace scope. Such an identifier is "known" in all functions from the point at which it's declared until the end of the file.
+   - Identifiers in the parameter list of a function prototype have function-prototype scope (p. 228).

# Section 6.12 Function Call Stack and Activation Records

+   - Stacks (p. 231) are known as last-in, first-out (LIFO) data structures—the last item pushed (inserted; p. 231) on the stack is the first item popped (removed; p. 231) from the stack.
+   - The function call stack (p. 232) supports the function call/return mechanism and the creation, maintenance and destruction of each called function's automatic variables.
+   - Each time a function calls another function, a stack frame or an activation record (p. 232) is pushed onto the stack containing the return address that the called function needs to return to the calling function, and the function call's automatic variables and parameters.
+   - The stack frame (p. 232) exists as long as the called function is active. When the called function returns, its stack frame is popped from the stack, and its local automatic variables no longer exist.

# Section 6.13 Functions with Empty Parameter Lists

+   - In C++, an empty parameter list is specified by writing either void or nothing in parentheses.

# Section 6.14 Inline Functions

C++ provides inline functions (p. 236) to help reduce function call overhead—especially for small functions. Placing the qualifier inline (p. 236) before a function's return type in the function definition advises the compiler to generate a copy of the function's code in every place that the function is called to avoid a function call.