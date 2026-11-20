| 11.1 Introduction | 11.8 Chained Exceptions |
| :--- | :--- |
| 11.2 Example: Divide by Zero without Exception Handling | 11.9 Declaring New Exception Types |
| 11.3 Example: Handling ArithmeticExceptions and InputMismatchExceptions | 11.10 Preconditions and Postconditions |
| 11.4 When to Use Exception Handling | 11.11 Assertions |
| 11.5 Java Exception Hierarchy | 11.12 (New in Java SE 7) Multi-catch: Handling Multiple Exceptions in One catch |
| 11.6 finally Block | 11.13 (New in Java SE 7) try-with-Resources: Automatic Resource Deallocation |
| 11.7 Stack Unwinding and Obtaining Information from an Exception Object | 11.14 Wrap-Up |

Summary | Self-Review Exercises | Answers to Self-Review Exercises | Exercises

# ## 11.1 Introduction

As you know from Chapter 7, an exception is an indication of a problem that occurs during a program’s execution. Exception handling enables you to create applications that can resolve (or handle) exceptions. In many cases, handling an exception allows a program to continue executing as if no problem had been encountered. The features presented in this chapter help you write robust and fault-tolerant programs that can deal with problems and continue executing or terminate gracefully. Java exception handling is based in part on the work of Andrew Koenig and Bjarne Stroustrup.¹

First, we demonstrate basic exception-handling techniques by handling an exception that occurs when a method attempts to divide an integer by zero. Next, we introduce several classes at the top of Java’s exception-handling class hierarchy. As you’ll see, only classes that extend Throwable (package java.lang) directly or indirectly can be used with exception handling. We then show how to use chained exceptions. When you invoke a method that indicates an exception, you can throw another exception and chain the original one to the new one—this enables you to add application-specific information to the original exception. Next, we introduce preconditions and postconditions, which must be true when your methods are called and when they return, respectively. We then present assertions, which can be used at development time to help debug your code. Finally, we introduce two new Java SE 7 exception-handling features—catching multiple exceptions with one catch handler and the new try-with-resources statement that automatically releases a resource after it’s used in the try block.

# ## 11.2 Example: Divide by Zero without Exception Handling

First we demonstrate what happens when errors arise in an application that does not use exception handling. Figure 11.1 prompts the user for two integers and passes them to method quotient, which calculates the integer quotient and returns an int result. In this

1. A. Koenig and B. Stroustrup, “Exception Handling for C++ (revised),” Proceedings of the Usenix C++ Conference, pp. 149–176, San Francisco, April 1990.