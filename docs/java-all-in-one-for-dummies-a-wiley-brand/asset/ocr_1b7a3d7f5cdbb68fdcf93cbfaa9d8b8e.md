message "It worked the second time!" on the console. (If you do, you're in an episode of _The Twilight Zone_.)

+   -> 33 This statement in the finally clause is always executed, no matter what happens. That's the second line in the console output came from.

After the finally clause executes, the `ArithmeticException` is thrown back up to the calling method, where it is caught by line 9. That's where the last line of the console output came from.

+   -> 35 If the division did work, this line would be executed after the `try` block ends, and you'd see the message "It worked after all." on the console.

+   -> 36 Then the `return` statement would return the result of the division.

# # Handling Checked Exceptions

Checked exceptions are exceptions that the designers of Java feel that your programs absolutely must provide for, one way or another. Whenever you code a statement that could throw a checked exception, your program must do one of two things:

+   * Catch the exception by placing the statement within a `try` statement that has a `catch` block for the exception.

+   * Specify a `throws` clause on the method that contains the statement to indicate that your method doesn't want to handle the exception, so it's passing the exception up the line.

This is known as the _catch-or-throw_ rule. In short, any method that includes a statement that might throw a checked exception must acknowledge that it knows the exception might be thrown. The method does this by handling it directly or by passing the exception up to its caller.

![](bbox=[0.12, 0.7, 0.2, 0.77])

To illustrate the use of checked exceptions, I have to use some classes with methods that throw them. Up to now, I've avoided introducing classes that throw checked exceptions, so the following illustrations use some classes you aren't yet familiar with. Don't worry about what those classes do or how they work. The point is to see how to handle the checked exceptions they throw.

# ## Viewing the catch-or-throw compiler error

Here's a program that uses a class called `FileInputStream`. To create an object from this class, you must pass the constructor a string that contains the path and name of a file that exists on your computer. If the file can't be found, the `FileInputStream` throws a `FileNotFoundException` that you must either catch or throw. This class is in the `java.io` package, so any program that uses it must include an `import java.io` statement.