![](bbox=[0.22, 0.1, 0.63, 0.23])

# Fig. 2.2 | Executing Welcome1 from the Command Prompt.

# 2.3 Modifying Your First Java Program

In this section, we modify the example in Fig. 2.1 to print text on one line by using multiple statements and to print text on several lines by using a single statement.

Displaying a Single Line of Text with Multiple Statements. Welcome to Java Programming! can be displayed several ways. Class Welcome2, shown in Fig. 2.3, uses two statements (lines 7–8) to produce the output shown in Fig. 2.1. [Note: From this point forward, we highlight with a yellow background the new and key features in each code listing, as we’ve done for lines 7–8.]

```
1 // Fig. 2.3: Welcome2.java
2 // Printing a line of text with multiple statements.
3
4 public class Welcome2
5 { // main method begins execution of Java application
6 public static void main(String[] args) {
7 System.out.print("Welcome to ");
8 System.out.println("Java Programming!");
9 } // end method main
10 } // end class Welcome2
```

Welcome to Java Programming!

# Fig. 2.3 | Printing a line of text with multiple statements.

The program is similar to Fig. 2.1, so we discuss only the changes here. Line 2 is an end-of-line comment stating the purpose of the program. Line 4 begins the Welcome2 class declaration. Lines 7–8 in method main

```
System.out.print("Welcome to ");
System.out.println("Java Programming!");
```

display one line of text. The first statement uses System.out’s method print to display a string. Each print or println statement resumes displaying characters from where the last print or println statement stopped displaying characters. Unlike println, after display-