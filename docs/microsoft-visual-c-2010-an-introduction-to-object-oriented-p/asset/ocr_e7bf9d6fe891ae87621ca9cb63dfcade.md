# Using the finally Block

When you have actions to perform at the end of a try...catch sequence, you can use a **finally block**, which executes whether the try block identifies any Exceptions or not. Typically, you use the finally block to perform clean-up tasks that must occur, regardless of whether any errors occurred or were caught. Figure 11-15 shows the format of a try...catch sequence that uses a finally block.

```
try
{
// Statements that might cause an Exception
}
catch(SomeException anExceptionInstance)
{
// What to do about it
}
finally
{
// Statements here execute
// whether an Exception occurred or not
}
```

Figure 11-15 General form of a try...catch block with a finally block

At first glance, it seems as though the finally block serves no purpose. When a try block works without error, control passes to the statements that come after the catch block. Additionally, if the try code fails and throws an Exception that is caught, then the catch block executes and control again passes to any statements that are coded after the catch block. Therefore, it seems as though the statements after the catch block always execute, so there is no need to place any statements within a special finally block. However, statements after the catch block might never execute for at least two reasons:

+   - An Exception for which you did not plan might occur.
+   - The try or catch block might contain a statement that terminates the application.

The possibility exists that a try block might throw an Exception for which you did not provide a catch. After all, Exceptions occur all the time without your handling them, as you saw in the first MilesPerGallon program at the beginning of this chapter. In case of an unhandled Exception, program execution stops immediately, sending the error to the operating system for handling and abandoning the current method. Likewise, if the try block contains an exit statement, execution stops immediately. When you include a finally block, you are assured that its enclosed statements will execute before the program is abandoned, even if the method concludes prematurely.

You can terminate an application with a statement such as Environment.Exit(0): The Environment.Exit() method is part of the System namespace. It terminates a program and passes the argument (which can be any integer) to the operating system. You also might exit a catch block with a break statement or a return statement. You encountered break statements when you learned about the switch statement and you learned about return statements when you studied methods.