Even though there are two variables named num, the program can only “see” one of them at a time because they are in different functions. When the program is executing in main, the num variable defined in main is visible. When anotherFunction is called, however, only variables defined inside it are visible, so the num variable in main is hidden. Figure 6-13 illustrates the closed nature of the two functions. The boxes represent the scope of the variables.

# Figure 6-13

![](bbox=[0.28, 0.22, 0.72, 0.37])

> **NOTE:** The parameters of a function are also local variables. Their scope is limited to the body of the function.

# Local Variable Lifetime

A local variable exists only while the function it is defined in is executing. This is known as the *lifetime* of a local variable. When the function begins, its parameter variables and any local variables it defines are created in memory, and when the function ends, they are destroyed. This means that any values stored in a function’s parameters or local variables are lost between calls to the function.

# Initializing Local Variables with Parameter Values

It is possible to use parameter variables to initialize local variables. Sometimes this simplifies the code in a function. Here is a modified version of the sum function we looked at earlier. In this version, the function’s parameters are used to initialize the local variable result.

```
int sum(int num1, int num2)
{
    int result = num1 + num2;
    return result;
}
```

# Global Variables

A global variable is any variable defined outside all the functions in a program, including main. The scope of a global variable is the portion of the program from the variable definition to the end of the entire program. This means that a global variable can be accessed by all functions that are defined after the global variable is defined. Program 6-16 shows two functions, main and anotherFunction, which access the same global variable, num.