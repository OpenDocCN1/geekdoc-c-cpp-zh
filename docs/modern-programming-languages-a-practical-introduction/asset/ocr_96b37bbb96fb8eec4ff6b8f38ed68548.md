```
> java Test
Exception in thread "main"
java.lang.ArrayIndexOutOfBoundsException: 0
at Test.main(Test.java:3)
```

Or it might be run with zero as the divisor:

```
> java Test 6 0
Exception in thread "main"
java.lang.ArithmeticException: / by zero
at Test.main(Test.java:5)
```

These are examples of exceptions in Java. An exception is an error condition that stops the ordinary flow of a computation.

In early languages, exceptions were fatal. The program that encountered an exception crashed. Perhaps, as in the Java examples above, it printed an error message that identified the kind of exception and the part of the program that caused it. Perhaps the program wrote a core dump—a copy of its memory at the time of the exception—before crashing, so that a post mortem examination could figure out what went wrong. But these things were, in early languages, extralingual; the language system or the operating system implemented these behaviors, but the language itself said nothing about them.

Most modern languages, including Java, have constructs for handling exceptions. A Java program can catch its own exceptions and even recover from them. This chapter will look at exception handling in Java.

When a language supports exception handling, it gives rise to a different programming style. Programmers find more uses for exceptions—things that would never have been treated as fatal conditions in the old days. Where exceptions used to be thought of as error conditions that stop the ordinary flow of a computation, they are now thought of as special cases in the ordinary flow of a computation. Some longer examples will demonstrate the style of programming that exception handling supports.

This is also the last chapter on Java, so it will conclude with an overview of the parts of Java that were skipped.

# 17.2 Throwable Classes

Many different kinds of exceptions are predefined for Java programs. Here are some common ones, with examples of Java code that would cause them: