> Exception handling is critical in operations that are prone to failure. For example, after you open a file, it might not exit, or when you attempt to connect to a remote server, the connection might be down.

exception to the rule—then the decision will execute many times when it is not needed. In other words, if a user enters 0 for gallonsOfGas in only one case out of 1000, then the if statement is executed unnecessarily 999 times. In that case, it is more efficient to eliminate the if test and instantiate an Exception object when needed.

When a program's main logic is interrupted by a series of if statements and decisions that might detect errors, the program can become more complicated and difficult to understand. The object-oriented approach to error handling separates a program's main tasks from code that deals with rare exceptions.

> Programmers use the phrase “sunny day case” to describe a scenario in which everything goes well and no errors occur.

# Understanding Object-Oriented Exception-Handling Methods

In object-oriented terminology, you “try” a procedure that may not complete correctly. A method that detects an error condition or Exception “throws” an Exception, and the block of code that processes the error “catches” the Exception.

When you write a block of code in which something can go wrong, you can place the code in a try block, which consists of the following elements:

+   • The keyword try

+   • A pair of curly braces containing statements that might cause Exceptions

You must code at least one catch block or finally block immediately following a try block. (You will learn about finally blocks later in this chapter.) Each catch block can “catch” one type of Exception. You create a catch block by typing the following elements:

+   • The keyword catch

+   • Parentheses containing an Exception type, and optionally, a name for an instance of the Exception type

+   • A pair of curly braces containing statements that deal with the error condition

Figure 11-3 shows the general format of a try...catch pair. The placeholder XxxException in the catch block represents the Exception class or any of its more specific subclasses. The placeholder XxxException is the data type of the anExceptionInstance object. A catch block looks a lot like a method named catch(), which takes an argument that is an instance of XxxException. However, it is not a method; it can catch only one object, it has no return type, and you cannot call it directly.