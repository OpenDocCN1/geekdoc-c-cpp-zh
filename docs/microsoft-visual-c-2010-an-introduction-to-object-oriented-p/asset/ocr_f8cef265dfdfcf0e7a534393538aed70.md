As stated earlier, Microsoft recommends that a catch block should not handle general Exceptions. They say that if you cannot predict all possible causes of an exception and ensure that malicious code cannot exploit the resulting application state, you should allow the application to terminate instead of handling the exception.

The catch block in Figure 11-14 accepts a more generic Exception type than either of the potentially error-causing try statements throw, so the generic catch block can act as a “catch-all” block. That is, when either a division arithmetic error or an array error occurs, the thrown error is “promoted” to an Exception error in the catch block. Through inheritance, DivideByZeroExceptions and IndexOutOfRangeExceptions are Exceptions.

Although a block of code can throw any number of Exception types, many developers believe that it is poor style for a block or method to throw more than three or four types. If it does, one of the following conditions might be true:

+   Perhaps the code block or method is trying to accomplish too many diverse tasks and should be broken up into smaller blocks or methods.

+   Perhaps the Exception types thrown are too specific and should be generalized, as they are in the TwoErrors3 program in Figure 11-14.

When you list multiple catch blocks following a try block, you must be careful that some catch blocks do not become unreachable. Unreachable blocks contain statements that can never execute under any circumstances because the program logic “can’t get there.” For example, if successive catch blocks catch an Exception and a DivideByZeroException, then even DivideByZeroExceptions will be caught by the Exception catch. The DivideByZeroException catch block is unreachable because the more general Exception catch block is in its way, and therefore the class will not compile.

Programmers also call unreachable code dead code.

# & Catching Multiple Exceptions

+   1. If you try more than one statement in a block, each error-generating statement throws an Exception.
+   2. You can write catch blocks that catch multiple Exception types.
+   3. When you list multiple catch blocks following a try block, you must be careful that some catch blocks do not become unreachable.