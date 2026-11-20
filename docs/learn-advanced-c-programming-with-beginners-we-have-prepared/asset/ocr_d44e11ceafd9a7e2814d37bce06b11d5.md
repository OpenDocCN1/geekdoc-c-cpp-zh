placeholders for values that will be passed when the function is called. The declaration informs the compiler about the types and order of the parameters.

# Function Definition with Parameters:

Later in the code, the greetUser function is defined. The definition includes the parameter types and names, and the function body enclosed in curly braces {}. Inside the function, the parameters name and age can be used as regular variables.

# Function Call with Arguments:

In the main function, the greetUser function is called twice with different arguments. The arguments are the actual values that will be assigned to the parameters when the function is executed.

Function parameters allow for the creation of flexible and reusable functions. They enable the same function to operate on different data without having to rewrite the entire function. In the example, the greetUser function can be used to greet users with different names and ages simply by passing different arguments.

It's important to match the types and order of the function parameters in the function declaration and definition with the types and order of the arguments provided when calling the function. This ensures that the values are correctly assigned to the corresponding parameters.

# C Function Declaration

A function declaration in C is a statement that provides information about a function to the compiler without specifying its implementation.

+   1.Definition:

A function declaration is a statement that informs the compiler about the existence, name, return type, and parameters of a function.

It does not include the actual implementation of the function.

+   2.Syntax:

The syntax for a function declaration includes the return type, function name, and the types of its parameters (if any).

```
Example: int add(int a, int b);
```

+   3.Placement: