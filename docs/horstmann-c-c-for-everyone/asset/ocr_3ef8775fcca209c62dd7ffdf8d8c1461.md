# WORKED EXAMPLE 5.1 Matching and Replacing Parts of a String

This Worked Example creates a function to find the first occurrence of one string in a given string and replace it with a second string.

![](bbox=[0.07, 0.115, 0.2, 0.195])

# WORKED EXAMPLE 5.2 Using a Debugger

In this Worked Example, you will learn how to use a debugger to find errors in a program.

![](bbox=[0.07, 0.26, 0.2, 0.335])

# 5.5 Functions Without Return Values

Use a return type of void to indicate that a function does not return a value.

Sometimes, you need to carry out a sequence of instructions that does not yield a value. If that instruction sequence occurs multiple times, you will want to package it into a function. In C++, you use the return type void to indicate the absence of a return value. Here is a typical example. Your task is to print a string in a box, like this: !Hello!

![](bbox=[0.57, 0.435, 0.9, 0.585])

A void function returns no value, but it can produce output.

However, different strings can be substituted for `Hello`. A function for this task can be defined as follows:

```
void box_string(string str)
```

Now you develop the body of the function in the usual way, by formulating a general method for solving the task.

+   - Print a line that contains the - character * n + 2 times, where n is the length of the string.
+   - Print a line containing the string, surrounded with a ! to the left and right.
+   - Print another line containing the - character * n + 2 times.

Here is the function implementation:

```
/*
Prints a string in a box.
@param str the string to print
*/
void box_string(string str)
{
```