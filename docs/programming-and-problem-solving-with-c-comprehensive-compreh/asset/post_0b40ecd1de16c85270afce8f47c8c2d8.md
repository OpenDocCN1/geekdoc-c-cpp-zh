
produces the following output:

```
**
```

Despite all of the blanks we included in the output statement, the asterisks print side by side because the blanks are not enclosed by quotes.

### Special Characters

We have already mentioned that to include a double-quote mark within a string, it must be preceded by a backslash (\"). C++ defines some additional special characters using the backslash prefix. Here we discuss three that are particularly useful.

We use the endl manipulator in an output stream to go to the next line. You can also use the newline character \n to place a newline operation directly in a string. The following two output statements both produce the same output:

```
cout << "The answer is:\n42\n";
cout << "The answer is:" << "\n" << "42" << endl;
```

They each display:

The answer is:

```
42
```

The second statement is clearly more readable, of course. Starting with Chapter 8, we'll encounter cases where embedding \n in a string makes sense. For now, we recommend always using endl.

If you want to include a single quote mark as a char literal within an output stream, then it must also be preceded by a backslash: '\''. Note that there is no problem including single quote marks in strings or writing a double quote directly as a char literal. For example, to output a double quote followed by a single quote, we can write either:

```
cout << "\"" << '\''; // Outputs "*
or
cout << "\"\"" << '\''; // Also outputs "*
```

Given that the backslash has these special uses, it is natural to wonder how a backslash would be output. The answer is that we must write two backslashes in a row:

### QUICK CHECK

- 2.3.1 What is used to control vertical spacing in an output statement? (p. 74)
- 2.3.2 What is the special character for newline? (p. 76)

## 2.4 Program Entry, Correction, and Execution

In this section, we examine the program entry process in general. You should consult the manual for your specific computer to learn the details.

### Entering a Program

The first step in entering a program is to get the computer's attention. With a personal computer, you just turn it on or wake it from sleep mode. If you're using a computer in an educational lab, you may need to log on by entering a user name and password.

Once the computer is ready to accept your commands, you tell it that you want to enter a program by having it run a development environment, which includes a code editor. The code editor is a program that allows you to create and modify the code for a program, which is then stored on a file.

**File** A named area in secondary storage that is used to hold a collection of data; the collection of data itself.

A file is a collection of data that has a name associated with it. You usually choose the name for the file when you create it with the editor. From that point on, you refer to the file by the name you've given it.

There are so many different types of editors, each with different features, that we can't begin to describe them all here. But we can describe some of their general characteristics.

A code editor is very much like a word processor. It allows you to type in a window and move around the file with your mouse and keyboard to make changes. In most development environments, the code editor also color-codes different parts of C++ syntax to make it easier to more distinctly see keywords, variables, comments, and so on. It will also help you to automatically indent lines of code. Some code editors check syntax as you type, flagging parts of your code that may not compile.

In many development environments, the compiler will automatically use the code editor to display the location where it detects an error in your code. Note, however, that a compiler sometimes detects an error in a place much different from where it actually occurred. For example, the compiler will point out the first place that an undeclared variable name is used, when the source of the error may be that you forgot a using statement.

### Compiling and Running a Program

Once your program is stored in a file, you compile it by issuing a command to run the C++ compiler. The compiler translates the program, then stores the machine language version into a file. The compiler may display messages indicating errors in the program, either in a separate window or in the editor.

If the compiler finds errors in your program (syntax errors), you have to determine their cause, fix them in the editor, and then run the compiler again. Once your program compiles without errors, you can run (execute) it.

Some systems automatically run a program when it compiles successfully. On other systems, you have to issue a separate command to run the program. Still other systems require that you specify an extra step called linking between compiling and running a program. Whatever series of commands your system uses, the result is the same: Your program is loaded into memory and executed by the computer.

Even though a program runs, it may still have errors in its design. The computer does exactly what you tell it to do, even if that's not what you wanted it to do. If your program doesn't do what it should (a logic error), you have to return to the algorithm and fix it, and then go back to the editor and fix the program. Finally, you compile and run the program again. This debugging process is repeated until the program does what it is supposed to do (see FIGURE 2.3).

### QUICK CHECK

![](img/bd41361c8cd4e736eeb035c1237fbe0f_139_0.png)

- 2.4.1 What does a compiler translate a program into? (p. 77)
- 2.4.2 What do we call an error that occurs when the program is executing? (p. 77)

![](img/bd41361c8cd4e736eeb035c1237fbe0f_139_1.png)

FIGURE 2.3 Debugging Process

## Printing a Chessboard

PROBLEM: Your college is hosting a chess tournament, and the people running the tournament want to record the final positions of the pieces in each game on a sheet of paper with a chessboard preprinted on it. Your job is to write a program to preprint these pieces of paper. The chessboard is an eight-by-eight pattern of squares that alternate between black and white, with the upper-left square being white. You need to print out squares of light characters (spaces) and dark characters (such as *) in this pattern to form the chessboard.

DISCUSSION: You could simply type up a program consisting of a series of output statements with alternating patterns of blanks and asterisks. But the organizers of the tournament aren't sure exactly what they want the chessboard to look like, and you decide it would be safer to write the program in a manner that allows the design of the chessboard to be modified easily.

It is easy to make a changeable chessboard if the design is built up using string variables. You can begin by defining string constants for rows of characters that make up the black and white areas. Then you can concatenate these constants to form variables containing the alternating patterns of black and white that are repeated to print a row of chessboard squares. For example, suppose your initial design for the chessboard looks like this:

![](img/bd41361c8cd4e736eeb035c1237fbe0f_141_0.png)

You can begin by defining constants for WHITE and BLACK that contain eight blanks and eight asterisks respectively, and then concatenate these together into variables that follow the patterns

```
WHITE + BLACK + WHITE + BLACK + WHITE + BLACK + WHITE + BLACK
```

and

```
BLACK + WHITE + BLACK + WHITE + BLACK + WHITE + BLACK + WHITE
```

These variables can then be printed with cout statements the appropriate number of times to create the chessboard.

From this discussion we know that there are two constants and two variables, as summarized in the following tables:

### CONSTANTS

| Name | Value | Function |
| :--- | :--- | :--- |
| BLACK | "*****" | Characters forming one line of a black square |
| WHITE | " " | Characters forming one line of a white square |

### VARIABLES

| Name | Data Type | Description |
| :--- | :--- | :--- |
| whiteRow | string | A row beginning with a white square |
| blackRow | string | A row beginning with a black square |

If we look carefully at the chessboard, the algorithm jumps out at us. We need to output five whiteRows, five blackRows, five whiteRows, five blackRows, five whiteRows, five blackRows, five whiteRows, five blackRows, five whiteRows, and five blackRows. We can summarize this in our algorithm to output the five whiteRows and five blackRows four times.

- Repeat four times
- Output five whiteRows
- Output five blackRows

![](img/bd41361c8cd4e736eeb035c1237fbe0f_142_0.png)
