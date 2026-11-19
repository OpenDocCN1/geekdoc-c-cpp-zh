![](bbox=[0.263, 0.083, 0.892, 0.148])

The program contains a **try** block and a **catch** block. The **try** block (lines 11–18) contains the code that is executed in normal circumstances. The **catch** block contains the code that is executed when **number2** is zero. When **number2** is zero, the program throws an exception by executing

# throw statement

```
throw number1;
```

# exception throwing exception

The value thrown, in this case **number1**, is called an **exception**. The execution of a throw statement is called **throwing an exception**. You can throw a value of any type. In this case, the value is of the **int** type.

When an exception is thrown, the normal execution flow is interrupted. As the name suggests, to “throw an exception” is to pass the execution from one place to another. The exception is caught by the **catch** block. The code in the **catch** block is executed to **handle the exception**. Afterward, the statement (line 25) after the **catch** block is executed.

# handle exception

The **throw** statement is analogous to a function call, but instead of calling a function, it calls a **catch** block. In this sense, a **catch** block is like a function definition with a parameter that matches the type of the value being thrown. However, after the **catch** block has been executed, the program control does not return to the **throw** statement; instead, it executes the next statement after the **catch** block.

# The identifier ex in the catch block header

# catch block parameter

acts very much like a parameter in a function. So, it is referred to as a **catch** block parameter. The type (e.g., **int**) preceding **ex** specifies the kind of exception the **catch** block can catch. Once the exception is caught, you can access the thrown value from this parameter in the body of a catch block.

In summary, a template for a **try**-**throw**-**catch** block may look like this:

```
try
{
    Code to try;
    Throw an exception with a throw statement or
    from function if necessary;
    More code to try;
}
catch (type ex)
{
    Code to process the exception;
}
```

An exception may be thrown directly using a **throw** statement in a **try** block, or a function may be invoked that throws an exception.

# omit catch block parameter

![](bbox=[0.31, 0.83, 0.85, 0.875])

```
try
{
    // ...
}
```