# Tracing Exceptions Through the Call Stack

+   1. The memory location where the computer stores the list of locations to which the system must return after a series of method calls is known as the stack trace.
+   2. If a method throws an Exception and does not catch it, then the Exception is thrown to the method that called the offending method.
+   3. When you catch an Exception, you can print the value of StackTrace to display a list of methods in the call stack so you can determine the location of the Exception.

# Creating Your Own Exception Classes

C# provides more than 100 categories of Exceptions that you can throw in your programs. However, C#'s creators could not predict every condition that might be an Exception in the programs you write. For example, you might want to declare an Exception when your bank balance is negative or when an outside party attempts to access your e-mail account. Most organizations have specific rules for exceptional data, such as “an employee number must not exceed three digits” or “an hourly salary must not be less than the legal minimum wage.” Of course, you can handle these potential error situations with if statements, but you also can create your own Exceptions.

> The C# documentation recommends that you create all Exception messages to be grammatically correct, complete sentences ending in a period.

To create your own Exception that you can throw, you can extend the ApplicationException class, which is a subclass of Exception, or you can extend Exception. As you saw earlier in the chapter, Microsoft’s advice on this matter has changed over time. Although you might see extensions of ApplicationException in classes written by others, the current advice is simply to derive your own classes from Exception. Either approach will produce workable programs.

Figure 11-28 shows a NegativeBalanceException class that extends Exception. This class passes an appropriate string message to its parent’s constructor. If you create an Exception and display its