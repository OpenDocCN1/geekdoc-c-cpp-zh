no. of subprograms depending on the functionality required by each subprogram. Each subprogram is viewed as a separate compartment or a module.

**Facilitation of team work:** Development of many real life applications calls for involvement of more than one programmer. This is mainly because of the larger size of the projects. The projects will normally be divided into a no. of modules and each module is assigned to a different programmer. Naturally, the programmers implement their modules using functions, which will be integrated together at the final stage.

**Simplification of software engineering tasks like testing and debugging:** The errors encountered in the code can easily be identified and fixed. Ease of identifying the location of the errors and correcting them is once again attributed to the flexibility provided by functions.

# 7.3 Classification of Functions

We can categorize functions into two types: (a) Built-in functions and (b) User-defined functions.

**Built-in functions** are those which are already made available as part of C++ library. They can be used by any programmer. Some of the examples of built-in functions are `sin()`, `cos()`, `strlen()` and `strcpy()`.

Whereas a **user-defined function** is written by a user to solve a problem. The strength of C++ lies in its flexibility in supporting development of user-defined functions at ease. The only user-defined function dealt with so far is `main()`.

Since the built-in functions are already available for use as part of the C++ library, it is enough if we know the purpose of the functions and the syntax of their usage. The list of most commonly used built-in functions, information about the functions like their syntax and their usage and the header file to be included are given in the Appendices towards the end of the book for reference.

We will now delve into the art of defining our own functions to accomplish the tasks which we come across.

The general form of defining a function is as follows:

```
return-type function-name(arguments)
{
   local variables;
   statements;
   return (expression);
}
```

The `return-type` refers to the data type of the value being returned by the function. The `function-name` is the name given to the function which is referred while using the function. It should be a valid identifier and it is better if it reflects the underlying purpose. The function name is followed by arguments declaration enclosed within a pair of parentheses. The first line consisting of return-type, function-name and arguments declaration enclosed within a pair of parentheses is usually referred to as the **function header**. The function header is followed by the local variables declaration part and a set of executable statements of the function enclosed within a pair of opening brace and closing brace. The local variables declaration part and the set of statements enclosed within braces is referred to as the **function body**.

**Function Header + Function Body = Function Definition**

A function, which is defined, can not be executed by itself. It has to be invoked by another function. It can be `main()` or any other function. A function which invokes another function is called **calling function** and the function which is invoked is termed as **called function**.