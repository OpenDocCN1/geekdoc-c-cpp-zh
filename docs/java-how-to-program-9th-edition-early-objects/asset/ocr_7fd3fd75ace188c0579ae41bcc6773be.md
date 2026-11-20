> **Error-Prevention Tip 2.7**
> 
> When attempting to run a Java program, if you receive a message such as "Exception in thread "main" java.lang.NoClassDefFoundError: Welcome1", your CLASSPATH environment variable has not been set properly. Please carefully review the installation instructions in the Before You Begin section of this book. On some systems, you may need to reboot your computer or open a new command window after configuring the CLASSPATH.

# ## 2.3 Modifying Our First Java Program

In this section, we modify the example in Fig. 2.1 to print text on one line by using multiple statements and to print text on several lines by using a single statement.

# ### Displaying a Single Line of Text with Multiple Statements

Welcome to Java Programming! can be displayed several ways. Class Welcome2, shown in Fig. 2.3, uses two statements (lines 9–10) to produce the output shown in Fig. 2.1. *(Note: From this point forward, we highlight the new and key features in each code listing, as we’ve done for lines 9–10.)*

```
1 // Fig. 2.3: Welcome2.java
2 // Printing a line of text with multiple statements.
3
4 public class Welcome2
5 {
6    // main method begins execution of Java application
7    public static void main( String[] args )
8    {
9       System.out.print( "Welcome to " );
10      System.out.println( "Java Programming!" );
11   } // end method main
12 } // end class Welcome2
```

```
Welcome to Java Programming!
```

**Fig. 2.3** | Printing a line of text with multiple statements.

The program is similar to Fig. 2.1, so we discuss only the changes here. Line 2

```
// Printing a line of text with multiple statements.
```

is an end-of-line comment stating the purpose of the program. Line 4 begins the Welcome2 class declaration. Lines 9–10 of method main

```
System.out.print( "Welcome to " );
System.out.println( "Java Programming!" );
```

display one line of text. The first statement uses System.out’s method print to display a string. Each print or println statement resumes displaying characters from where the last print or println statement stopped displaying characters. Unlike println, after printing its argument, print does not position the output cursor at the beginning of the next line in the command window—the next character the program displays will appear immediately after the last character that print displays. Thus, line 10 positions the first character