# ## Definition

A function is a group of statements that together perform a task. Every C++ program has at least one function, which is **main()**, and all the most trivial programs can define additional functions.

You can divide up your code into separate functions. How you divide up your code among different functions is up to you, but logically the division usually is so each function performs a specific task.

The C++ standard library provides numerous built-in functions that your program can call. For example, function **strcat()** to concatenate two strings, function **memcpy()** to copy one memory location to another location and many more functions.

Different programming languages name functions differently like a method or a sub-routine or a procedure etc.

# ## Defining a Function

The general form of a C++ function definition is as follows:

```
return_type function_name( parameter list ) {

   body of the function

}
```

A C++ function definition consists of a function header and a function body. Here are all the parts of a function:

+   - **Return Type**: A function may return a value. The `return_type` is the data type of the value the function returns. Some functions perform the desired operations without returning a value. In this case, the `return_type` is the keyword **void**.

+   - **Function Name**: This is the actual name of the function. The function name and the parameter list together constitute the function signature.

+   - **Parameters**: A parameter is like a placeholder. When a function is invoked, you pass a value to the parameter. This value is referred to as actual parameter or argument. The parameter list refers to the type, order, and number of the parameters of a function. Parameters are **optional**; that is, a function may contain no parameters.

+   - **Function Body**: The function body contains a collection of statements that define what the function does.