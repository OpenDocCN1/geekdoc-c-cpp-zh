# Related Guidelines

+   MITRE CWE CWE-460. Improper cleanup on thrown exception
+   CWE-584. Return inside finally block
+   CWE-248. Uncaught exception
+   CWE-705. Incorrect control flow scoping

# Bibliography

+   [Bloch 2005a] Puzzle 41. Field and stream
+   [Chess 2007] 8.3, Preventing Resource Leaks (Java)
+   [Harold 1999]
+   [J2SE 2011] The try-with-resources statement

# ERR06-J. Do not throw undeclared checked exceptions

Java requires that each method address every checked exception that can be thrown during its execution either by handling the exception within a try-catch block or by declaring that the exception can propagate out of the method (via the throws clause). Unfortunately, there are a few techniques that permit undeclared checked exceptions to be thrown at runtime. Such techniques defeat the ability of caller methods to use the throws clause to determine the complete set of checked exceptions that could propagate from an invoked method. Consequently such techniques must not be used to throw undeclared checked exceptions.

# Noncompliant Code Example (Class.newInstance())

This noncompliant code example throws undeclared checked exceptions. The undeclaredThrow() method takes a Throwable argument, and invokes a function that will throw the argument without declaring it. While undeclaredThrow() catches any exceptions the function declares that it might throw, it nevertheless throws the argument it is given without regard to whether the argument is one of the declared exceptions.

This noncompliant code example also violates rule ERR07-J. However, because of exception ERR08-EX0, it does not violate rule ERR08-J. Any checked exception thrown by the default constructor of java.lang.Class.newInstance() is propagated to the caller, even though Class.newInstance() declares that it throws only InstantiationException and IllegalAccessException. This noncompliant code example demonstrates one way to use Class.newInstance() to throw arbitrary checked and unchecked exceptions.