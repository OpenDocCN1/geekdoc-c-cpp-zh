# # CHAPTER 3 Expressions and Interactivity

+   ### TOPICS
+   
+   | Section | Title | Section | Title |
+   |---|---|---|---|
+   | 3.1 | The cin Object | 3.10 | Focus on Object-Oriented Programming: More About Member Functions |
+   | 3.2 | Mathematical Expressions | 3.11 | More Mathematical Library Functions |
+   | 3.3 | When You Mix Apples and Oranges: Type Conversion | 3.12 | Focus on Debugging: Hand Tracing a Program |
+   | 3.4 | Overflow and Underflow | 3.13 | Focus on Problem Solving: A Case Study |
+   | 3.5 | Type Casting | 3.14 | Introduction to File Input and Output |
+   | 3.6 | Named Constants | | |
+   | 3.7 | Multiple Assignment and Combined Assignment | | |
+   | 3.8 | Formatting Output | | |
+   | 3.9 | Formatted Input | | |

# ## 3.1 The cin Object

> > CONCEPT: The cin object can be used to read data typed at the keyboard.

![](bbox=[0.09, 0.69, 0.18, 0.8])

So far you have written programs with built-in data. Without giving the user an opportunity to enter his or her own data, you have initialized the variables with the necessary starting values. These types of programs are limited to performing their task with only a single set of starting data. If you decide to change the initial value of any variable, the program must be modified and recompiled.

In reality, most programs ask for values that will be assigned to variables. This means the program does not have to be modified if the user wants to run it several times with different sets of data. For example, a program that calculates payroll for a small business might ask the user to enter the name of the employee, the hours worked, and the hourly pay rate. When the paycheck for that employee has been printed, the program could start over again and ask for the name, hours worked, and hourly pay rate of the next employee.