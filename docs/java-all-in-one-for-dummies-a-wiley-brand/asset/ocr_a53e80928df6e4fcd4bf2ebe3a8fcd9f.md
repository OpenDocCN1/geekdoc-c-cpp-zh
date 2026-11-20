![](bbox=[0.23, 0.13, 0.5, 0.37])

Figure 2-1: The Environment Variables dialog box.

+   4. In the System Variables list, scroll to the Path variable, select it, and then click the Edit button.

A little dialog box pops up to let you edit the value of the Path variable.

+   5. Add the JDK bin folder to the beginning of the Path value.

Use a semicolon to separate the bin folder from the rest of the information that may already be in the path.

> Note: The name of the bin folder may vary on your system, as in this example:

```
C:\Program Files\java\jdk1.8.0_\bin;other directories...
```

+   6. Click OK three times to exit.

The first OK gets you back to the Environment Variables dialog box; the second OK gets you back to the System Properties dialog box; and the third OK closes the System Properties dialog box.

For Linux or Solaris, the procedure depends on which shell you're using. For more information, consult the documentation for the shell you're using.

# Using Java's Command-Line Tools

Java comes with several command-line tools that you can run directly from a command prompt. The two most important are javac, the Java compiler used to compile a program, and java, the runtime command used to run a Java program. These tools work essentially the same way no matter what operating system you're using.