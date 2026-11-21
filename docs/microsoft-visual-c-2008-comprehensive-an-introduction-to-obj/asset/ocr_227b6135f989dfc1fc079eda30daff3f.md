> > NOTE If an application might throw several types of exceptions, you can try some code, catch the possible exception, try some more code, catch the possible exception, and so on. Usually, however, the superior approach is to try all the statements that might throw exceptions, then include all the needed catch blocks and an optional finally block. This is the approach shown in Figure 9-17, and it usually results in logic that is easier to follow.

You often can avoid using a finally block, but you would need repetitious code. For example, instead of using the finally block in the pseudocode in Figure 9-17, you could insert the statement “If the file is open, close it” as both the last statement in the try block and the second-to-last statement in the catch block, just before the program exits. However, writing code just once in a finally block is clearer and less prone to error.

> > NOTE Java and C++ provide try and catch blocks. Java also provides a finally block, but C++ does not.

> > NOTE Many well-designed programs that try code do not include any catch blocks; instead, they contain only try-finally pairs. The finally block is used to release resources that other applications might be waiting for, such as database connections.

# ## TWO TRUTHS AND A LIE: USING THE finally BLOCK

+   1. When a finally block follows a try block, it executes whether the try block identifies any Exceptions or not.
+   2. Typically, you use a finally block to perform clean-up tasks that must occur after an Exception has been thrown and caught.
+   3. Statements that follow a try-catch pair might never execute because an unplanned Exception might occur, or the try or catch block might contain a statement that quits the application.

# # HANDLING AN Exception WITH A LOOP

Different programs require different ways of handling Exceptions. In some programs you write, you simply want to display an error message when an Exception occurs. In others, you want to remedy the situation the same way every time, such as setting a result to 0. In yet others, you want to keep trying the offending code until it is correct. In these cases, you can place a try...catch block within a loop that continues to execute until the code is successful.