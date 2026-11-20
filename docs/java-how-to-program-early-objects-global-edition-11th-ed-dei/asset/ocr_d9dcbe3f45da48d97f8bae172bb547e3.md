# *The Compiler and Unchecked Exceptions*

Unlike checked exceptions, the Java compiler does *not* examine the code to determine whether an unchecked exception is caught or declared. Unchecked exceptions typically can be prevented by proper coding. For example, the unchecked ArithmeticException thrown by method quotient (lines 9–12) in Fig. 11.3 can be avoided if the method ensures that the denominator is not zero before performing the division. Unchecked exceptions *are not required* to be listed in a method’s throws clause—even if they are, it’s *not required* that such exceptions be caught by an application.

**Software Engineering Observation 11.9**
Although the compiler does not enforce the catch-or-declare requirement for unchecked exceptions, provide appropriate exception-handling code when it’s known that such exceptions might occur. For example, a program should process the NumberFormatException from Integer method parseInt, even though NumberFormatException is an indirect subclass of RuntimeException (and thus an unchecked exception). This makes your programs more robust.

# *Catching Subclass Exceptions*

If a catch handler is written to catch superclass exception objects, it can also catch all objects of that class’s subclasses. This enables catch to handle related exceptions polymorphically. You can catch each subclass individually if they require different processing.

# *Only the First Matching catch Executes*

If multiple catch blocks match a particular exception type, only the *first* matching catch block executes when an exception of that type occurs. It’s a compilation error to catch the *exact same type* in two different catch blocks associated with a particular try block. However, there can be several catch blocks that match an exception—i.e., several catch blocks whose types are the same as the exception type or a superclass of that type. For example, we’d follow a catch block for type ArithmeticException with a catch block for type Exception—both would match ArithmeticExceptions, but only the first matching catch block would execute.

**Common Programming Error 11.3**
Placing a catch block for a superclass exception type before other catch blocks that catch subclass exception types would prevent those catch blocks from executing, so a compilation error occurs.

**Error-Prevention Tip 11.3**
Catching subclass types individually is subject to error if you forget to test for one or more of the subclass types explicitly; catching the superclass guarantees that objects of all subclasses will be caught. Positioning a catch block for the superclass type after all other subclass catch blocks ensures that all subclass exceptions are eventually caught.

**Software Engineering Observation 11.10**
In industry, throwing or catching type Exception is discouraged—we use it in this chapter simply to demonstrate exception-handling mechanics. In subsequent chapters, we generally throw and catch more specific exception types.