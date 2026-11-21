
To run the program from the command line, you simply type the program name—for example, ThreeLines. You can also type the full filename, ThreeLines.exe, but it is not necessary to include the extension.

## COMPILING CODE FROM WITHIN THE VISUAL STUDIO IDE

As an alternative to using the command line, you can compile and write your program within the Visual Studio IDE. This approach has several advantages:

- Some of the code you need is already created for you.
- The code is displayed in color, so you can more easily identify parts of your program. Reserved words appear in blue, comments in green, and identifiers in black.
- If error messages appear when you compile your program, you can double-click an error message and the cursor will move to the line of code that contains the error.
- Other debugging tools are available. You will become more familiar with these tools as you develop more sophisticated programs.

Figure 1-10 shows a program written in the editor of the Visual Studio IDE. You can see that the environment looks like a word processor, containing menu options such as File, Edit, and Help, and buttons with icons representing options such as Save, Copy, and Paste. You will learn about some of these options later in this chapter and continue to learn about more of them as you work with C# in the IDE.

![](img/eb7f478c8faf5839c481ed4df6f56c8b_49_0.png)

Figure 1-10 ThreeLines program as it appears in Visual Studio Express Edition

### TWO TRUTHS AND A LIE: WRITING AND COMPILING A C# PROGRAM

1. After you write and save a program, you must compile it into intermediate language and then the C# just in time (JIT) compiler must translate the intermediate code into executable code.
2. You can compile and execute a C# program from the command line or within the Integrated Development Environment (IDE) that comes with Visual Studio.
3. Many programmers prefer to compile their programs from the command line because it provides features such as color-coded keywords and automatic statement completion.

The true statement is #2. Programmers who prefer the command line prefer its simplicity. Programmers who prefer the Visual Studio IDE prefer the color-coded keywords and statement completion.

## ALTERNATE WAYS TO WRITE A Main() METHOD

Figures 1-8 and 1-10 show a Main() method with the following header:

```
public static void Main()
```

Using the return type void and listing nothing between the parentheses that follow Main is just one way to write a Main() method header in a program. (However, it is the first way listed in the C# documentation, and it is the convention that this book uses.)

Figure 1-11 shows an alternate way to write the Main() method header in the ThreeLines class. The shaded phrase string[] args is a parameter to the Main() method. A string is a data type that can hold a series of characters. The square brackets indicate that you can include a list or array of those strings. In Figure 1-11, args is a programmer-chosen name for the memory location where the list of strings is stored. Although you can use any identifier, args is traditional.

> **NOTE** In Chapter 6, you will create other methods that can accept parameters.

Use this format for the `Main()` method header if you need to access command-line arguments passed in to your application. For example, if you issued the following command, then the strings “yes,” “no,” and “maybe” would be stored at the memory location named args:

```
cs ThreeLines yes, no, maybe
```

> **NOTE** In particular, Java programmers might prefer the version of `Main()` that includes the `string[] args` parameter because, conventionally, they write their main methods with the same parameter.

Even if you do not need access to command-line arguments, you can still use the version of the `Main()` method header that references them. You should use this form for your `Main()` method headers if your instructor at school or supervisor at work indicates you should follow this convention.

Some programmers prefer to write the `ThreeLines` class `Main()` method as shown in Figure 1-12. The shaded keyword `int` replaces `void` in the method header, indicating that the method returns an integer value. If you use this form of method header, then the last statement in the `Main()` method must be a return statement that returns an integer. By convention, a return value of 0 means an application ended without error. The value might be used by your operating system or another program that uses your program.

```
using System;
public class ThreeLines
{
   public static int Main(string[] args)
   {
      Console.WriteLine("Line one");
      Console.WriteLine("Line two");
      Console.WriteLine("Line three");
      return 0;
   }
}
```

Figure 1-12 A Main() method with an int return type

> **NOTE** You will learn more about the `int` data type in Chapter 2. You will learn more about how to return values from methods in Chapter 6.

> **NOTE** In particular, C++ programmers might prefer the version of `Main()` that returns an `int` because, conventionally, they write their main methods with an `int` return type.

Even if you do not need to use a return value from a Main() method, you can still use the version of the Main() method header that uses a return value. You should use this form for your Main() method headers if your instructor at school or supervisor at work indicates you should follow this convention.

![](img/eb7f478c8faf5839c481ed4df6f56c8b_52_0.png)

## YOU DO IT

Now that you understand the basic framework of a program written in C#, you are ready to enter your first C# program into a text editor so you can compile and execute it. It is a tradition among programmers that the first program you write in any language produces “Hello, world!” as its output. You will create such a program now. To create a C# program, you can use the editor that is included as part of the Microsoft Visual Studio IDE. (The C# compiler, other language compilers, and many development tools also are contained in the IDE, which is where you build, test, and debug your C# application.) Alternatively, you can use any text editor. There are advantages to using the C# editor to write your programs, but using a plain text editor is simpler when you are getting started.

## ENTERING A PROGRAM INTO AN EDITOR

To write your first C# program:

1. Start any text editor, such as Notepad, and open a new document, if necessary.
2. Type the class header public class Hello. In this example, the class name is Hello.
3. Press the Enter key and type the class-opening curly brace {. Press Enter again to start a new line.
4. Type three spaces to indent, and write the Main() method header: public static void Main() Press Enter to start a new line.
5. Type three spaces to indent, type {, and then press Enter.
6. Type six spaces so the next statement will be indented within the curly braces of the Main() method. Type the one executing statement in this program: **System.Console.Out.WriteLine("Hello, world!");**
7. Press Enter, type three spaces, type a closing curly brace for the Main() method, press Enter, and type a closing curly brace for the class. Your code should look like Figure 1-13.

![](img/eb7f478c8faf5839c481ed4df6f56c8b_53_0.png)

Figure 1-13 The Hello class

8. Choose a location that is meaningful to you to save your program. For example, you might create a folder named C# on your hard drive. Within that folder, you might create a folder named Chapter.01 in which you will store all the examples and exercises in this chapter. If you are working in a school lab, you might be assigned a storage location of your school's server, or you might prefer to store your examples on a USB drive or other portable storage media. Save the program as **Hello.cs**. It is important that the file extension be .cs, which stands for C Sharp. If the file has a different extension, the compiler for C# will not recognize the program as a C# program.

> **NOTE:** Many text editors attach their own filename extension (such as .txt or .doc) to a saved file. Double-check your saved file to ensure that it does not have a double extension (as in Hello.cs.txt). If the file has a double extension, rename it. If you type quotes surrounding a filename (as in "Hello.cs"), most editors will save the file as you specify, without adding their own extension. If you use a word-processing program as your editor, select the option to save the file as a plain text file.

## COMPILING AND EXECUTING A PROGRAM FROM THE COMMAND LINE

To compile and execute your Hello program from the command line:

1. Go to the command prompt on your system. For example, in Vista or Windows XP, click **Start**, click **All Programs**, click **Accessories**, and click **Command Prompt**. Change the current directory to the name of the folder that holds your program.

If your command prompt indicates a path other than the one you want, you can type `cd` and then press Enter to return to the root directory. You can then type `cd` to change the path to the one where your program resides. For example, if you stored your program file in a folder named Chapter.01 within a folder named C#, then you can type the following:

```
cd C#\Chapter.01
```

The command `cd` is short for **change directory**.
