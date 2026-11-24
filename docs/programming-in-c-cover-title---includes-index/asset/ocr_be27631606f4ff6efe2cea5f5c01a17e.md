There are two parameter names in the parameter list of the function add. I have read that if the number of arguments is incorrect or the types of arguments are not compatible with the types of parameters, the compile time error is issued. In the call to function add only one argument is given instead of two, but still the code is executing. Why is the compiler not showing an error?

The compiler does not show an error because it is a default argument. A function that provides a default argument for a parameter can be invoked with or without an argument for that parameter. If an argument is not provided, the default argument value is used, but if it is provided it overrides the default argument value.

# 27. What are variable argument functions? How are they created?

> Backward Reference: Refer Section 5.3.2.2 for a description on variable argument functions.

28. A variable argument function can have a variable number of arguments, so it is not possible to list the type and number of all the arguments that might be passed to a function. Therefore, how can I make declaration for a variable argument function, and how is type checking done for a variable argument function?

> Backward Reference: Refer to the role of ellipses mentioned in Section 5.3.2.2 to answer this question.

29. Are the following declarations equivalent?
1. void func();
2. void func(parameter_list,...);
3. void func(...);

No, the specified declarations are not equivalent. In declaration 1, func is declared as a function that accepts no arguments. In declaration 2, func is declared as a function that at least accepts the arguments of the specific type mentioned in the parameter list. In declaration 3, func is declared as a function that can take zero or more arguments.

# 30. Why does the following piece of code not compile successfully?

```
test_function()
{
    printf("Control is now in test function");
    return;
}
main()
{
    printf("There is a simple call to a test function");
    test_function();
    printf("Control returns to main after executing test function");
}
```

The code does not compile successfully because the return type of the function test_function is not specified. By default, it would be considered as int. In the body of the function test_function, the first form of the return statement (i.e. return) is used, but it can only be used if the return type of the function is void. That is why the compiler shows an error. There are two ways of removing this error: