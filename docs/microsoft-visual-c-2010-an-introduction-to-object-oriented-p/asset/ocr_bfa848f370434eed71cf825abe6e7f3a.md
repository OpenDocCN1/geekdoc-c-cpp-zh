# Handling Exceptions Thrown from Outside Methods

+   1. When methods from other classes throw Exceptions, the methods do not have to catch them; instead, your calling program can catch them, and you can decide what to do.

+   2. Often, you do not want a method to handle its own Exception; in many cases, you want the method to check for errors, but you do not want to require a method to handle an error if it finds one.

+   3. When you design classes containing methods that have statements that might throw Exceptions, you should make sure your class handles each Exception appropriately.

The false statement is #3. When you design classes containing methods that might throw Exceptions, you most frequently should create the methods so they throw the Exception, but not handle it.

# Tracing Exceptions Through the Call Stack

When one method calls another, the computer's operating system must keep track of where the method call came from, and program control must return to the calling method when the called method is complete. For example, if MethodA() calls MethodB(), the operating system has to “remember” to return to MethodA() when MethodB() ends. Similarly, if MethodB() calls MethodC(), then while MethodC() is executing, the computer needs to “remember” that it will return to MethodB() and eventually to MethodA(). The memory location where the computer stores the list of locations to which the system must return is known as the **call stack**.

If a method throws an Exception and does not catch it, then the Exception is thrown to the next method “up” the call stack; in other words, it is thrown to the method that called the offending method. Consider this sequence of events:

+   1. MethodA() calls MethodB().

+   2. MethodB() calls MethodC().

+   3. MethodC() throws an Exception.