valid names for function. After the first letter we can use numeric values and additional underscores characters.

+   4) No special symbols other than an underscore can be allowed in a function name.

# # The return Statement

The return statement is a keyword that is used to stop execution of the current function and transfer control back to the function call or function calling code. The return statement also sends or returns a single value to the function call or function calling point. When a return statement returns a value to the calling point of the program then we declare a variable in the calling point of the program to take the return value of the return statement. Following is the general syntax of the return statement:

```
return Variable_name; or return (Expression);
```

# # Passing Variables to a Function

The function parameters or arguments are used to send values or data from function calling point to the function definition or function body. To send values or data from function calling point to the function definition or function body, variables are declared in the function calling point and then these variables are assigned to the arguments of a function at the function calling point and send to the function definition or the function body. Each argument or parameter of a function can carry a single variable at a time. A single function can take one or more arguments or parameters at the same time. The arguments or parameters of a function can be of the same type or of different types. We can pass variables to a function in two ways either by values or by reference. When we declare a variable then a memory space or a memory location is reserved for that variable and a memory address is assigned to that memory space or that memory location. A variable always store value to its associated memory location. A memory location of a variable can be accessed by the address of that memory location. When we pass the actual variables to a function then it is called passing variables by value and when we pass the memory addresses of variables to a function then it is