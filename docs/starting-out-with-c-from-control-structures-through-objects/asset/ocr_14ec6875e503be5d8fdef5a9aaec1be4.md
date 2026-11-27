When the lines are properly arranged the program should display the following on the screen:

In 1492 Columbus sailed the ocean blue.

Rearrange the lines in the correct order. Test the program by entering it on the computer, compiling it, and running it.

# 2.2 The cout Object

CONCEPT: Use the cout object to display information on the computer's screen.

In this section you will learn to write programs that produce output on the screen. The simplest type of screen output that a program can display is console output, which is merely plain text. The word console is an old computer term. It comes from the days when a computer operator interacted with the system by typing on a terminal. The terminal, which consisted of a simple screen and keyboard, was known as the console.

On modern computers, running graphical operating systems such as Windows or Mac OS X, console output is usually displayed in a window such as the one shown in Figure 2-1. In C++ you use the cout object to produce console output. (You can think of the word cout as meaning console output.)

# Figure 2-1 A Console Window

![](bbox=[0.24, 0.56, 0.77, 0.79])

cout is classified as a stream object, which means it works with streams of data. To print a message on the screen, you send a stream of characters to cout. Let's look at line 7 from Program 2-1:

```
cout << "Programming is great fun!";
```

Notice that the << operator is used to send the string “Programming is great fun!” to cout. When the << symbol is used this way, it is called the stream insertion operator. The item immediately to the right of the operator is sent to cout and then displayed on the screen.