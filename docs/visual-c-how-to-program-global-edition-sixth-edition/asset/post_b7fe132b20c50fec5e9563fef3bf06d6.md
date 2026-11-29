
- a) Manipulating the Form's properties. Change the Text property of the Form to Alarm Clock. Change the Font property to 9pt Segoe UI. Change the Size property of the Form to 438, 170.
- b) Adding Buttons to the Form. Add seven Buttons to the Form. Change the Text property of each Button to the appropriate text. Align the Buttons as shown.
- c) Adding a GroupBox to the Form. GroupBoxes are like Panels, except that GroupBoxes display a title. Change the Text property to AM/PM, and set the Size property to 100, 50. Center the GroupBox horizontally on the Form.
- d) Adding AM/PM RadioButtons to the GroupBox. Place two RadioButtons in the GroupBox. Change the Text property of one RadioButton to AM and the other to PM. Align the RadioButtons as shown.
- e) Adding the Label to the Form. Add a Label to the Form and change its Text property to 00:00:00. Change the BorderStyle property to Fixed3D and the BackColor to Black. Use the Font property to make the text bold and 12pt. Change the ForeColor to 511- (located in the Web tab) to make the time stand out against the black background. Position the Label as shown.

## 2.11 (Radio GUI) Create the GUI for the radio as shown in Fig. 2.40. [Note: The image used in this exercise is located in this chapter's examples folder.]

![](img/0bb58a0bf8cd9ce396869b1f2d921360_103_0.png)

Fig. 2.40 | Radio GUI.

- a) Manipulating the Form's properties. Change the Font property to 9pt Segoe UI. Change the Form's Text property to Radio and the Size to 427, 194.
- b) Adding the Pre-set Stations GroupBox and Buttons. Set the GroupBox's Size to 180, 55 and its Text to Pre-set Stations. Add six Buttons to the GroupBox. Set each one's Size to 23, 23. Change the Buttons' Text to 1, 2, 3, 4, 5, 6, respectively.
- c) Adding the Speakers GroupBox and CheckBoxes. Set the GroupBox's Size to 120, 55 and its Text to Speakers. Add two CheckBoxes to the GroupBox. Set the Text properties for the CheckBoxes to Rear and Front.
- d) Adding the Power On/Off Button. Add a Button to the Form. Set its Text to Power On/Off and its Size to 75, 55.
- e) Adding the Volume Control GroupBox, the Mute CheckBox and the Volume TrackBar. Add a GroupBox to the Form. Set its Text to Volume Control and its Size to 180, 70. Add a CheckBox to the GroupBox. Set its Text to Mute. Add a TrackBar to the GroupBox.
- f) Adding the Tuning GroupBox, the radio station Label and the AM/FM RadioButtons. Add a GroupBox to the Form. Set its Text to Tuning and its Size to 120, 70. Add a Label to the GroupBox. Set its AutoSize to False, its Size to 40, 44, its BackColor to Black, its ForeColor to Silver, its Font to 12pt bold and its TextAlign to MiddleCenter. Set its Text to 92.9. Place the Label as shown in the figure. Add two RadioButtons to the GroupBox. Set the Text of one to AM and of the other to FM.
- g) Adding the image. Add a PictureBox to the Form. Set its SizeMode to StretchImage and its Size to 35, 70. Set the Image property to MusicNote.gif (located in this chapter's examples folder).

## Introduction to C# App Programming

![](img/0bb58a0bf8cd9ce396869b1f2d921360_105_0.png)

### Objectives

In this chapter you'll:

- Write simple C# apps using code rather than visual programming.
- Input data from the keyboard and output data to the screen.
- Use C# 6's string interpolation to create formatted strings by inserting values into string literals.
- Declare and use data of various types.
- Store data in memory and retrieve it.
- Use arithmetic operators.
- Determine the order in which operators are applied.
- Write decision-making statements with equality and relational operators.

- 3.1 Introduction
- 3.2 Simple App: Displaying a Line of Text
- 3.2.1 Comments
- 3.2.2 using Directive
- 3.2.3 Blank Lines and Whitespace
- 3.2.4 Class Declaration
- 3.2.5 Class Declaration
- 3.2.6 Main Method
- 3.2.7 Displaying a Line of Text
- Matching Left ({) and Right (}) Braces
- 3.3 Creating a Simple App in Visual Studio
- 3.3.1 Creating the Console App
- 3.3.2 Changing the Name of the App File
- 3.3.3 Writing Code and Using IntelliSense
- 3.3.4 Compiling and Running the App
- 3.3.5 Syntax Errors, Error Messages and the Error List Window
- 3.4 Modifying Your Simple C# App
- 3.4.1 Displaying a Single Line of Text with Multiple Statements
- 3.4.2 Displaying Multiple Lines of Text with a Single Statement
- 3.5 String Interpolation
- 3.6 Another C# App: Adding Integers
- 3.6.1 Declaring the int Variable number1
- 3.6.2 Declaring Variables number2 and sum
- 3.6.3 Prompting the User for Input
- 3.6.4 Reading a Value into Variable number1
- 3.6.5 Prompting the User for Input and Reading a Value into number2
- 3.6.6 Summing number1 and number2
- 3.6.7 Displaying the sum with string Interpolation
- 3.6.8 Performing Calculations in Output Statements
- 3.7 Memory Concepts
- 3.8 Arithmetic
- 3.8.1 Arithmetic Expressions in Straight-Line Form
- 3.8.2 Parentheses for Grouping Subexpressions
- 3.8.3 Rules of Operator Precedence
- 3.8.4 Sample Algebraic and C# Expressions
- 3.8.5 Redundant Parentheses
- 3.9 Decision Making: Equality and Relational Operators
- 3.10 Wrap-Up
- Summary | Terminology | Self-Review Exercises | Answers to Self-Review Exercises | Exercises | Making a Difference Exercises

### 3.1 Introduction

We now introduce C# programming. Most of the C# apps you'll study in this book process information and display results. In this chapter, we introduce console apps—these input and output text in a console window, which in Windows is known as the Command Prompt.

We begin with several examples that simply display messages on the screen. We then demonstrate an app that obtains two numbers from a user, calculates their sum and displays the result. You’ll perform various arithmetic calculations and save the results for later use. Many apps contain logic that makes decisions—the last example in this chapter demonstrates decision-making fundamentals by showing you how to compare numbers and displaying messages based on the comparison results. For example, the app displays a message indicating that two numbers are equal only if they have the same value. We analyze each code example one line at a time.

### 3.2 Simple App: Displaying a Line of Text

Let’s consider a simple app that displays a line of text. Figure 3.1 shows the app’s source code and its output. The app illustrates several important C# features. Each app we present in this book includes line numbers, which are not part of actual C# code. In the Before You Begin section following the Preface, we show how to display line numbers for your C# code in Visual Studio. We’ll soon see that line 10 does the real work of the app—namely, displaying the phrase Welcome to C# Programming! on the screen. We now discuss each line of the app.

```
1 // Fig. 3.1: Welcome1.cs
2 // Text-displaying app.
3
4 using System;
5
6 class Welcome1
7 {
8    // Main method begins execution of C# app
9    static void Main()
10   {
11      Console.WriteLine("Welcome to C# Programming!");
12   } // end Main
13 } // end class Welcome1
```

Welcome to C# Programming!

Fig. 3.1 | Text-displaying app.

### 3.2.1 Comments

Line 1

```
// Fig. 3.1: Welcome1.cs
```

begins with //, indicating that the remainder of the line is a comment. You’ll insert comments to document your apps and improve their readability. The C# compiler ignores comments, so they do not cause the computer to perform any action when the app executes. We begin every source-code file with a comment indicating the figure number and the name of the file in which the code is stored.

A comment that begins with // is called a single-line comment, because it terminates at the end of the line on which it appears. A // comment also can begin in the middle of a line and continue until the end of that line (as in lines 7, 11 and 12).

Delimited comments such as

```
/* This is a delimited comment.
   It can be split over many lines. */
```

can be split over several lines. This type of comment begins with the delimiter /* and ends with the delimiter */. All text between the delimiters is ignored by the compiler.

> **Common Programming Error 3.1**
> 
> Forgetting one of the delimiters of a delimited comment is a syntax error. A programming language’s syntax specifies the grammatical rules for writing code in that language. A syntax error occurs when the compiler encounters code that violates C#’s language rules. In this case, the compiler does not produce an executable file. Instead, it issues one or more error messages to help you identify and fix the incorrect code. Syntax errors are also called compiler errors, compile-time errors or compilation errors, because the compiler detects them during the compilation phase. You cannot execute your app until you correct all the compilation errors in it. We’ll see that some compile-time errors are not syntax errors.
