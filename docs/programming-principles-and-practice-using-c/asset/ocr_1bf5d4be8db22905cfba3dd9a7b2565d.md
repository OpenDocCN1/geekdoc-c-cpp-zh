+   - 7.1 Introduction
+   - 7.2 Input and output
+   - 7.3 Error handling
+   - 7.4 Negative numbers
+   - 7.5 Remainder: %
+   - 7.6 Cleaning up the code
+     - 7.6.1 Symbolic constants
+     - 7.6.2 Use of functions
+     - 7.6.3 Code layout
+     - 7.6.4 Commenting
+   - 7.7 Recovering from errors
+   - 7.8 Variables
+     - 7.8.1 Variables and definitions
+     - 7.8.2 Introducing names
+     - 7.8.3 Predefined names
+     - 7.8.4 Are we there yet?

# 7.1 Introduction

When your program first starts running “reasonably,” you’re probably about halfway finished. For a large program or a program that could do harm if it misbehaved, you will be nowhere near halfway finished. Once the program “basically works,” the real fun begins! That’s when we have enough working code to experiment with ideas.

In this chapter, we will guide you through the considerations a professional programmer might have trying to improve the calculator from Chapter 6. Note that the questions asked about the program and the issues considered here are far more interesting than the calculator itself. What we do is to give an example of how real programs evolve under the pressure of requirements and constraints and of how a programmer can gradually improve code.

# 7.2 Input and output

If you look back to the beginning of Chapter 6, you’ll find that we decided to prompt the user with

Expression:

and to report back answers with

Result:

In the heat of getting the program to run, we forgot all about that. That’s pretty typical. We can’t think of everything all the time, so when we stop to reflect, we find that we have forgotten something.

For some programming tasks, the initial requirements cannot be changed. That’s usually too rigid a policy and leads to programs that are unnecessarily poor solutions to the problems that they are written to solve. So, let’s consider