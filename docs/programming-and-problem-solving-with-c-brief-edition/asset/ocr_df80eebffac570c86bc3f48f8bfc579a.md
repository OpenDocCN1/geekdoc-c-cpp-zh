The second statement is clearly more readable, of course. Starting with Chapter 8, we'll encounter cases where embedding \n in a string makes sense. For now, we recommend always using endl.

If you want to include a single quote mark as a char literal within an output stream, then it must also be preceded by a backslash: '"'. Note that there is no problem including single quote marks in strings or writing a double quote directly as a char literal. For example, to output a double quote followed by a single quote, we can write either:

```
cout << '"' << '"'; // Outputs "
```

or

```
cout << '\\' << '\\'; // Also outputs "
```

Given that the backslash has these special uses, it is natural to wonder how a backslash would be output. The answer is that we must write two backslashes in a row:

```
cout << '\\'; // Outputs \\
```

+   2.3.1 What is used to control vertical spacing in an output statement? (p. 77)
+   2.3.2 What is the special character for newline? (p. 78)

# 2.4 Program Entry, Correction, and Execution

In this section, we examine the program entry process in general. You should consult the manual for your specific computer to learn the details.

# Entering a Program

The first step in entering a program is to get the computer's attention. With a personal computer, you just turn it on or wake it from sleep mode. If you're using a computer in an educational lab, you may need to log on by entering a user name and password.

File A named area in secondary storage that is used to hold a collection of data, the collection of data itself.

Once the computer is ready to accept your commands, you tell it that you want to enter a program by having it run a development environment, which includes a code editor. The code editor is a program that allows you to create and modify code for a program, which is then stored on a file.

A file is a collection of data that has a name associated with it. You usually choose the name for the file when you create it with it. From that point on, you refer to the file by the name you've given it.

There are so many different types of editors, each with different features, that we can't begin to describe them all here. But we can describe some of their general characteristics.

A code editor is very much like a word processor. It allows you to type in a window and move around the file with your mouse and keyboard to make changes. In most development environments, the code editor also color-codes different parts of C++ syntax to make it easier to more distinctly see keywords, variables, comments, and so on. It will also help you to automatically indent lines of code. Some code editors check syntax as you type, flagging parts of your code that may not compile.

In many development environments, the compiler will automatically use the code editor to display the location where it detects an error in your code. Note, however, that a compiler