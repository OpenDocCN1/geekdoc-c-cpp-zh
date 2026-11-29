+   3.1 Introduction
+   3.2 Simple App: Displaying a Line of Text
+   3.2.1 Comments
+   3.2.2 using Directive
+   3.2.3 Blank Lines and Whitespace
+   3.2.4 Class Declaration
+   3.2.5 Class Declaration
+   3.2.6 Main Method
+   3.2.7 Displaying a Line of Text
+   Matching Left ({) and Right (}) Braces
+   3.3 Creating a Simple App in Visual Studio
+   Studio
+   3.3.1 Creating the Console App
+   3.3.2 Changing the Name of the App File
+   3.3.3 Writing Code and Using IntelliSense
+   3.3.4 Compiling and Running the App
+   3.3.5 Syntax Errors, Error Messages and the Error List Window
+   3.4 Modifying Your Simple C# App
+   3.4.1 Displaying a Single Line of Text with Multiple Statements
+   3.4.2 Displaying Multiple Lines of Text with a Single Statement
+   3.5 String Interpolation
+   3.6 Another C# App: Adding Integers
+   3.6.1 Declaring the int Variable number1
+   3.6.2 Declaring Variables number2 and sum
+   3.6.3 Prompting the User for Input
+   3.6.4 Reading a Value into Variable number1
+   3.6.5 Prompting the User for Input and Reading a Value into number2
+   3.6.6 Summing number1 and number2
+   3.6.7 Displaying the sum with string Interpolation
+   3.6.8 Performing Calculations in Output Statements
+   3.7 Memory Concepts
+   3.8 Arithmetic
+   3.8.1 Arithmetic Expressions in Straight-Line Form
+   3.8.2 Parentheses for Grouping Subexpressions
+   3.8.3 Rules of Operator Precedence
+   3.8.4 Sample Algebraic and C# Expressions
+   3.8.5 Redundant Parentheses
+   3.9 Decision Making: Equality and Relational Operators
+   3.10 Wrap-Up
+   Summary | Terminology | Self-Review Exercises | Answers to Self-Review Exercises | Exercises | Making a Difference Exercises

# ## 3.1 Introduction

We now introduce C# programming. Most of the C# apps you'll study in this book process information and display results. In this chapter, we introduce console apps—these input and output text in a console window, which in Windows is known as the Command Prompt.

We begin with several examples that simply display messages on the screen. We then demonstrate an app that obtains two numbers from a user, calculates their sum and displays the result. You’ll perform various arithmetic calculations and save the results for later use. Many apps contain logic that makes decisions—the last example in this chapter demonstrates decision-making fundamentals by showing you how to compare numbers and displaying messages based on the comparison results. For example, the app displays a message indicating that two numbers are equal only if they have the same value. We analyze each code example one line at a time.

# ## 3.2 Simple App: Displaying a Line of Text

Let’s consider a simple app that displays a line of text. Figure 3.1 shows the app’s source code and its output. The app illustrates several important C# features. Each app we present in this book includes line numbers, which are not part of actual C# code. In the Before You Begin