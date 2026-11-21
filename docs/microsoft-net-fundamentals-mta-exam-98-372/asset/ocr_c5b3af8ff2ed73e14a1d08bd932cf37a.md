**CERTIFICATION READY**
What is a console application?
4.2

A console application is a program designed to be used via a text-based interface. A commonly used console application in Windows is the command window (cmd.exe). Each console application has an associated input stream that maintains a queue of input events, such as keystrokes. Each console application also has an associated output stream, which is used to display the output messages.

Console applications can interactively read characters from the console window and can also get input via the command-line parameters. The output of the console application is written to the console window.

A console application is best suited for tasks that require minimal or no user interface. Think of these applications as commands. You issue the command on the command line (optionally passing a parameter) and the application accomplishes the specified task and optionally displays a message summarizing the action. Console applications can also be chained by taking advantage of the command piping provided by Windows. With **command piping**, you can pass the output of a command as an input to another command, thereby creating more powerful commands by combining simple commands.

**TAKE NOTE**
To enable reading from or writing to the console from a Windows Forms application, set the project's Output Type to Console Application in the project's properties.

Occasionally, GUI-based applications might also want to interact with the console. For example, if a Windows-based application encounters a fault at runtime and fails to create the user interface, the application might resort to displaying messages on a console window that might help a user or an administrator troubleshoot the fault.

# Using the Console Class

In this section, you'll learn how to use the System.Console class for input and output in a console application.

The Console class in the System namespace provides methods to interact with the console window. Table 5-1 lists some of the methods of the Console class that helps you read data from and write data to the console window.

**Table 5-1**
Methods available to read data from and write data to the console window

| METHOD NAME | DESCRIPTION |
|---|---|
| Read | Reads the next character from the input stream as an integer. If there are no more characters to be read, a negative one (-1) is returned. The return type of the Read method is an int but you can convert the return value to the Char struct by using the Convert.ToChar() method. The Char struct provides several methods for working with character data. An example is the Char.IsLetter() method which checks if a given letter is a letter or not. |
| ReadKey | Reads the next character or function key pressed by the user as ConsoleKeyInfo. |
| ReadLine | Reads the next line of characters from the input stream as a string. |
| Write | Writes text to the output stream |
| WriteLine | Writes text to the output stream, followed by the line terminator character. |

Visual Studio provides a Console Application template, as you have seen in the previous lessons, to quickly create a console application. The following exercise shows you how to use the methods of the Console class for input and output.