There are, by the way, two conventional ways for a Java program to run: as an application or as an applet. This example is an application. A Java language system runs it by executing the main method of a class. A Java application is like an ordinary program in any other language. It can read and write files, open and close windows, and do anything else the operating system and hardware permit. By contrast, an applet is a Java program that runs under a Web browser. An applet's powers are strictly limited to ensure security, to make sure, for example, that visiting a Web page with a Java applet in it cannot give your computer a virus. Applets have no main method, but instead have methods for responding to particular events. For example, an applet has a paint method that the system calls whenever the applet needs to redraw its part of the Web page. The Java API includes a predefined Applet class that provides an appropriate interface for applets. As usual, this book will not be looking at the extensive Java API, so the Java examples will present applications rather than applets.

# 13.7 Conclusion

This chapter introduced Java. It introduced the following parts of the language:

+   - The Java types int, char, double, boolean, null, and String, and how to write constants of each type.
+   - The pure Java operators +, -, *, /, %, <, >, <=, >=, ==, !=, &&, ||, |, &, and !.
+   - The conditional (x ? y : z) expression.
+   - Operators with side effects (+=, -=, *=, /=, %=, ++, and --).
+   - Calling instance methods, and the String instance methods length, equals, charAt, and toUpperCase.
+   - Calling class methods, and the String class methods named valueOf.
+   - Object creation expressions with the new keyword.
+   - Simple statements: expression statements, compound statements, declaration statements, and the if, while, and return statements.
+   - Class definitions, using the public and private access specifiers.

This is enough Java to complete the exercises that follow.

# Exercises

Unless the exercise says otherwise, you should implement your solutions to these exercises in an imperative, object-oriented style. Test your solutions with a Driver class, as we did in this chapter.