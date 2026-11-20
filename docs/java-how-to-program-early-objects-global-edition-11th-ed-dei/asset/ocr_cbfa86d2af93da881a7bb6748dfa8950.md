+   - 2.1 Introduction
+   - 2.2 Your First Program in Java: Printing a Line of Text
+   - 2.2.1 Compiling the Application
+   - 2.2.2 Executing the Application
+   - 2.3 Modifying Your First Java Program
+   - 2.4 Displaying Text with printf
+   - 2.5 Another Application: Adding Integers
+   - 2.51 import Declarations
+   - 2.52 Declaring and Creating a Scanner to Obtain User Input from the Keyboard
+   - 2.53 Prompting the User for Input
+   - 2.54 Declaring a Variable to Store an Integer and Obtaining an Integer from the Keyboard
+   - 2.55 Obtaining a Second Integer from the Keyboard
+   - 2.56 Using Variables in a Calculation
+   - 2.57 Using Variables in the Calculation Result
+   - 2.58 Java API Documentation
+   - 2.59 Declaring and Initializing Variables in Separate Statements
+   - 2.6 Memory Concepts
+   - 2.7 Arithmetic
+   - 2.8 Decision Making: Equality and Relational Operators
+   - 2.9 Wrap-Up
+   - Summary | Self-Review Exercises | Answers to Self-Review Exercises | Exercises | Making a Difference

# ## 2.1 Introduction

This chapter introduces Java programming. We begin with examples of programs that display (output) messages on the screen. We then present a program that obtains (inputs) two numbers from a user, calculates their sum and displays the result. You’ll learn how to instruct the computer to perform arithmetic calculations and save their results for later use. The last example demonstrates how to make decisions. The application compares two numbers, then displays messages that show the comparison results. You’ll use the JDK command-line tools to compile and run this chapter’s programs. If you prefer to use an integrated development environment (IDE), we’ve also posted getting-started videos at

http://www.deitel.com/books/jhtp11 for the three most popular Java IDEs—Eclipse, NetBeans and IntelliJ IDEA.

# ## 2.2 Your First Program in Java: Printing a Line of Text

A Java application is a computer program that executes when you use the java command to launch the Java Virtual Machine (JVM). Sections 2.2.1–2.2.2 discuss how to compile and run a Java application. First we consider a simple application that displays a line of text. Figure 2.1 shows the program followed by a box that displays its output.

```
1 // Fig. 2.1: Welcome1.java
2 // Text-printing program.
3
4 public class Welcome1 {
5 // main method begins execution of Java application
6 public static void main(String[] args) {
7 System.out.println("Welcome to Java Programming!");
8 } // end method main
9 } // end class Welcome1
```

Fig. 2.1 | Text-printing program. (Part 1 of 2).