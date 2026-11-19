# Key Terms

| Term | Page | Term | Page |
| :--- | :--- | :--- | :--- |
| actual parameter | 229 | global variable | 245 |
| ambiguous invocation | 240 | information hiding | 262 |
| argument | 229 | inline function | 244 |
| automatic variable | 248 | local variable | 245 |
| bottom-up implementation | 264 | parameter list | 229 |
| divide and conquer | 262 | pass-by-reference | 253 |
| formal parameter (i.e., parameter) | 229 | pass-by-value | 250 |
| function abstraction | 262 | reference variable | 252 |
| function declaration | 241 | scope of variable | 245 |
| function header | 229 | static local variable | 248 |
| function overloading | 239 | stepwise refinement | 262 |
| function prototype | 241 | stub | 264 |
| function signature | 229 | top-down implementation | 264 |

# Chapter Summary

+   1. Making programs modular and reusable is a goal of software engineering. Functions can be used to develop modular and reusable code.
+   
+   2. The function header specifies the return value type, function name, and parameters of the function.
+   
+   3. A function may return a value. The returnValueType is the data type of the value that the function returns.
+   
+   4. If the function does not return a value, the returnValueType is the keyword void.
+   
+   5. The parameter list refers to the type, order, and number of the parameters of a function.
+   
+   6. The arguments that are passed to a function should have the same number, type, and order as the parameters in the function signature.
+   
+   7. The function name and the parameter list together constitute the function signature.
+   
+   8. Parameters are optional; that is, a function may contain no parameters.
+   
+   9. A value-returning function must return a value when the function is finished.
+   
+   10. A return statement can be used in a void function for terminating the function and returning control to the function's caller.
+   
+   11. When a program calls a function, program control is transferred to the called function.
+   
+   12. A called function returns control to the caller when its return statement is executed or its function-ending closing brace is reached.
+   
+   13. A value-returning function also can be invoked as a statement in C++. In this case, the caller simply ignores the return value.