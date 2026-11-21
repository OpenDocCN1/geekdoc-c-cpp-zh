# # Commenting code

You will often see two forward slashes (//) followed by ordinary text in C# code. These are comments. They are ignored by the compiler but are very useful for developers because they help document what a program is actually doing. Take, for instance, the following example:

```
Console.ReadLine(); // Wait for the user to press the Enter key
```

The compiler skips all text from the two slashes to the end of the line. You can add multiline comments that start with a forward slash followed by an asterisk (/*). The compiler skips everything until it finds an asterisk followed by a forward slash sequence (*/), which could be many lines further down, as shown here:

```
/* This is a multi-line comment
All text is ignored by the compiler
until the closing comment sequence of characters */
```

You are encouraged to document your code with as many meaningful comments as necessary. You can also use comments to temporarily disable one or more lines of code, typically during testing or debugging.

# # Creating a graphical application

So far, you’ve used Visual Studio 2022 to create and run a basic console application. The Visual Studio 2022 programming environment also contains everything you need to create graphical applications for Windows 10 and Windows 11. These templates are referred to as Universal Windows Platform (UWP) apps because they enable you to create apps that function on any device that runs Windows, such as desktop computers, tablets, and phones. You can design the user interface (UI) of a Windows application interactively. Visual Studio 2022 then generates the program statements to implement the user interface you’ve designed.

Visual Studio 2022 provides you with two views of a graphical application: the Code and Text Editor window, which you use to modify the code and program logic for a graphical application, and the Design View window, which you use to lay out your UI. You can switch between the two views whenever you want.

In the following set of exercises, you’ll learn how to create a graphical application by using Visual Studio 2022. This program will display a simple form containing a box where you can enter your name and a button that, when selected, displays a personalized greeting in a message box.

> > Note If you want more information about the specifics of writing UWP apps, the chapters in Part IV of this book provide much more detail and guidance.