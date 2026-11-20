# WHAT YOU LEARNED IN THIS CHAPTER

| TOPIC | CONCEPT |
| :--- | :--- |
| Functions | Functions should be compact units of code with a well-defined purpose. A typical program will consist of a large number of small functions, rather than a small number of large functions. |
| Function prototypes | Always provide a function prototype for each function defined in your program, positioned before you call that function. |
| Reference parameters | Passing values to a function using a reference can avoid the copying implicit in the pass-by-value transfer of arguments. Parameters that are not modified in a function should be specified as const. |
| Returning references or pointers | When returning a reference or a pointer from a function, ensure that the object being returned has the correct scope. Never return a pointer or a reference to an object that is local to a function. |
| static variables in a function | A static variable that is defined within the body of a function retains its value from one function call to the next. |