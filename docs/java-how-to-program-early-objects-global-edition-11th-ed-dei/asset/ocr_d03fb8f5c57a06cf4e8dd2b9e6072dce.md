By automatically compiling and executing code as you complete each expression or statement, JShell eliminates the overhead of

+   - creating a class containing the code you wish to test,
+   - compiling the class and
+   - executing the class.

Instead, you can focus on interactively discovering and experimenting with Java's language and API features. If you enter code that does not compile, JShell immediately reports the errors. You can then use JShell's editing features to quickly fix and re-execute the code.

# 25.3.1 Starting a JShell Session

To start a JShell session in:

+   - Microsoft Windows, open a Command Prompt then type jshell and press Enter.
+   - macOS (formerly OS X), open a Terminal window then type the following command and press Enter.
+   - Linux, open a shell window then type jshell and press Enter.

```
$ JAVA_HOME/bin/jshell
```

The preceding commands execute a new JShell session and display the following message and the jshell> prompt:

```
|  Welcome to JShell -- Version 9-ea
|  For an introduction type: /help intro
jshell>
```

In the first line above, "Version 9-ea" indicates that you're using the ea (that is, early access) version of JDK 9. JShell precedes informational messages with vertical bars (|). You are now ready to enter Java code or JShell commands.

# 25.3.2 Executing Statements

> [Note: As you work through this chapter, type the same code and JShell commands that we show at each jshell> prompt to ensure that what you see on your screen will match what we show in the sample outputs.]

JShell has two input types:

+   - Java code (which the JShell documentation refers to as snippets) and
+   - JShell commands.

In this section and Section 25.3.3, we begin with Java code snippets. Subsequent sections introduce JShell commands.

You can type any expression or statement at the jshell> prompt then press Enter to execute the code and see its results immediately. Consider the program of Fig. 2.1, which we show again in Fig. 25.1. To demonstrate how System.out.println works, this program required many lines of code and comments, which you had to write, compile and execute. Even without the comments, five code lines were still required (lines 4 and 6–9).