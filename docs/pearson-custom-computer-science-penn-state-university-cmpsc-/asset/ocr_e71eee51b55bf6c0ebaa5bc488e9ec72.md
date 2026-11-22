# ## 2 The cout Object

**CONCEPT:** Use the cout object to display information on the computer's screen.

In this section you will learn to write programs that produce output on the screen. The simplest type of screen output that a program can display is console output, which is merely plain text. The word console is an old computer term. It comes from the days when a computer operator interacted with the system by typing at a terminal. The terminal, which consisted of a simple screen and keyboard, was known as the console.

On modern computers, running graphical operating systems such as Windows or Mac OS X, console output is usually displayed in a window such as the one shown in Figure 1. In C++ you use the cout object to produce console output. (You can think of the word cout as meaning console output.)

# Figure 1 A Console Window

![](bbox=[0.25, 0.415, 0.82, 0.64])

cout is classified as a stream object, which means it works with streams of data. To print a message on the screen, you send a stream of characters to cout. Let's look at line 7 from Program 1:

```
cout << "Programming is great fun!";
```

Notice that the << operator is used to send the string "Programming is great fun!" to cout. When the << symbol is used this way, it is called the stream insertion operator. The item immediately to the right of the operator is sent to cout and then displayed on the screen.

The stream insertion operator is always written as two less-than signs with no space between them. Because you are using it to send a stream of data to the cout object, you can think of the stream insertion operator as an arrow that must point toward cout. This is illustrated in Figure 2.

Program 2 is another way to write the same program.

![](bbox=[0.07, 0.74, 0.15, 0.8])