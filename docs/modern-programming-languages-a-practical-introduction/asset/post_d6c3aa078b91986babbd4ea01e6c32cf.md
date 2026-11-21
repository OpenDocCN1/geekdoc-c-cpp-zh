
/**
 * Pop the two top integers from the stack, subtract
 * the second from the first, and push their integer
 * difference.
 * @throws EmptyStack if stack runs out
 */
public void subtract() throws EmptyStack {
    int i = pop();
    int j = pop();
    push(i - j);
}

The exception-throwing method solves some of the problems of other error-handling methods. Unlike the preconditions-only method, it provides a sensible error message if the program does not handle the error. The EmptyStack class could even be defined with a detailed error message like this:

```
public class EmptyStack extends Exception {
    public EmptyStack() {
        super("Trying to pop an empty stack.");
    }
}
```

That way, if the error is not caught, at least the user sees something more meaningful than NullPointerException.

Unlike the preconditions-only method, the exception-throwing method does not expose unwanted implementation details. An array-based implementation of IntStack could still throw the same exception. Unlike the total-definition approach, throwing an exception catches errors right away. Unlike the error-flagging approach, it does not require the caller to explicitly check for an error. Unlike the fatal-error approach, it still leaves things flexible for the caller. The caller can decide whether to handle the exception. For client methods like add, subtract, multiply, and divide that want to immediately terminate their computations in the event of an error, exceptions work out very well. The default behavior for exceptions—terminating the method and passing the exception back to the caller—is exactly what these methods want. But a client method that wants to take a different action can do so by catching the exception.

All this is not to say that exceptions are the best solution for every error-handling problem. It is, as always, up to the programmer to choose the best technique for each situation. But exceptions are an important technique to have in your repertoire. Exceptions are available in many modern, high-level languages. PL/I was the first widely used language to include exception handling. Other languages with exception handling include C++, Ada, and ML.

## 17.7 Finally

There is one last part to the syntax of the `try` statement: the optional `finally` block. Here, as promised, is the full syntax for the `try` statement:

```
<try-statement> ::= <try-part> <catch-parts>
                      | <try-part> <catch-parts> <finally-part>
                      | <try-part> <finally-part>
<try-part>      ::= try <compound-statement>
<catch-parts>   ::= <catch-part> <catch-parts> | <catch-part>
<catch-part>    ::= catch (<type> <variable-name>) <compound-statement>
<finally-part>  ::= finally <compound-statement>
```

If the `<try-part>` finishes without getting an exception, the `<finally-part>` is executed. If the `<try-part>` throws an exception that is caught by one of the `<catch-parts>`, the `<finally-part>` is executed (after the `<catch-part>`). If the `<try-part>` throws an exception that is not caught by any of the `<catch-parts>`, the `<finally-part>` is executed (before the statement terminates with an uncaught exception). In short, the `<finally-part>` is always executed when the `<try-statement>` is finished, no matter what else happens.

A `finally` block is used for cleanup operations: code that absolutely must be executed at the end of the `try` statement. Suppose you want to open a file, work with it, and then close it. You might write a sequence of method calls like this:

```
file.open();
workWith(file);
file.close();
```

(These are not real Java API calls.) Suppose something goes wrong inside the `workWith` method, so that it throws an exception (and does not catch it). Then the final statement, `file.close()`, is never executed. This can be a serious problem. To absolutely guarantee that the file is closed, you would use a `try` block with a `finally` clause, like this:

```
file.open();
try {
  workWith(file);
} finally {
  file.close();
}
```

Often, a `finally` block is used in combination with `catch` blocks, like this:

```
System.out.print("*1");
try {
    System.out.print("*2");
    if (true) throw new Exception();
    System.out.print("*3");
}
catch (Exception e) {
    System.out.print("*4");
}
finally {
    System.out.print("*5");
}
System.out.println("*6");
```

The code fragment above prints the line "12456." The statement that would have printed 3 is not executed because of the exception. (The `if (true)` is necessary to make Java compile this fragment without complaining about unreachable code.) What would happen if the statement `throw new Exception()` were changed to `throw new Throwable()`? (See if you can figure it out before reading on.) If the thrown exception is of the class `Throwable`, it will still not print 3 because of the exception. It will not print 4 because the exception is not caught. It will print 5 because the finally block always executes. It will not print 6. Since the exception was uncaught, the statement after the try statement is not executed. The effect of the entire fragment is to print "125", then terminate with an exception.

## 17.8 Conclusion—Farewell to Java

This chapter showed the `try` and `throw` statements in Java. It explored some examples showing the use of checked and unchecked exceptions for error handling. This is the end of the introduction to Java.

Java is a popular language at present. There is no shortage of books, courses, and online tutorials to help you learn more about it. Here is a list of some of the parts of Java that were skipped:

- Fundamentals—Some of Java's primitive types—byte, short, long, and float—were skipped. Also some kinds of Java statements were skipped. Only the while loop was shown, but Java has a full collection of C-like looping constructs: do loops and for loops, with break and continue statements. Java does not have a goto statement, but does have labels that can be the target of a break or continue. For conditional execution, only the if statement was discussed, but Java also has a C-like switch statement for multiple-way branching. There is also an `assert` statement for checking program assertions at runtime.

- Refinements—Java allows “inner classes” to be defined inside any scope: inside other classes, in blocks, and even in expressions. This is very useful for creating classes that are meant to be used in only one scope. We saw Java generics only briefly; there’s much more to learn about them. Inner classes and generics were not part of the original design of Java, but were added later largely in response to popular demand.

- Packages—Cooperating classes in Java are ordinarily grouped into labeled namespaces called packages. The default visibility for fields and methods is called _package access_. If `public`, `private`, or `protected` is not specified, the field or method is visible from all other classes in the same package. An entire Java application can be written in a single package, as has been done here, but most significant Java programs use multiple packages. The Java API comes in many separate packages.

- Threads—Java supports _concurrent programs_, programs that contain multiple threads running simultaneously. The API includes ways to create and manage multiple threads. The language itself includes constructs that threads can use to synchronize their operations.

- API—Java is a fairly small language with a very large API. The API includes container classes (stacks, queues, hash tables, and so on) and classes for implementing graphical user interfaces, for 2D and 3D graphics, for advanced mathematics, for network and file I/O, for encryption and security, for remote method invocation, and for interfacing to databases and other tools.

## Exercises

Exercise 1 Write a class that implements the following interface:

```
/**
 * An interface for iterators over the chars in a
 * string. It is expected that implementers will
 * have a constructor that takes a string
 * parameter--the string over which to iterate.
 */
public interface CharIter {
/**
 * Test whether there are more characters to go.
 * @return true if more chars (next can be called)
 */
boolean hasNext();
```
