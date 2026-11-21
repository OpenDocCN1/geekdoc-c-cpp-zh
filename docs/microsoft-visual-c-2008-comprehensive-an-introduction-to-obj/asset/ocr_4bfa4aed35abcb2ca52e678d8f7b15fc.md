Figure 9-3 shows the general format of a try...catch pair. The placeholder XxxException represents the Exception class or any of its more specific subclasses. If an Exception occurs during the execution of the try block, then the statements in the catch block will execute. If no Exception occurs within the try block, then the catch block will not execute. Either way, the statements following the catch block execute normally.

```
try
{
    // Statements including some that might cause an Exception
}
catch (XxxException anExceptionInstance)
{
    // Do something about it
}
// Statements here execute whether there was an Exception or not
```

# Figure 9-3 General form of a try...catch pair

> NOTE As XxxException implies, Exception classes typically are created using Exception as the second half of the name, as in SystemException and ApplicationException. The compiler does not require this naming convention, but the convention does make Exception descendants easier to identify.

Any one of the statements you place within the try block in Figure 9-3 might throw an Exception. If one is thrown, it goes to the catch block, in which its local identifier is anExceptionInstance. A catch block looks a lot like a method named catch(), which takes an argument that is an instance of XxxException. However, it is not a method; it has no return type and you can't call it directly.

> Some programmers refer to a catch block as a catch clause.

For example, Figure 9-4 contains a program in which the statements that prompt for, accept, and use gallonsOfGas are encased in a try block. Figure 9-5 shows two executions of the program. In the first execution, a usable value is entered for gallonsOfGas and the program operates normally, bypassing the catch block. In the second execution, however, the user enters 0 for gallonsOfGas. When division is attempted, an Exception object is automatically created and thrown. The catch block catches it, where it becomes known as e. The statements in the catch block set mpg to 0 and display a message. Whether the catch block executes or not, the final Writeline() statement that follows the catch block's closing curly brace executes.

> NOTE When you compile the program in Figure 9-4, you receive a warning that e is declared but never used. You can declare a variable to hold the thrown Exception, but you do not want to use it in this example, so you can safely ignore the warning. If you do not want to use the caught Exception object within a catch block, then you do not have to provide an instance name for it. For example, in Figure 9-4, the catch clause could begin as follows:
> catch(Exception)
> 
> In later examples in this chapter, the Exception object will be used to provide information. In those cases, it is required to have an identifier.