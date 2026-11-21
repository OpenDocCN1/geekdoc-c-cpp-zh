
named WriteLine—it actually provides 19 different versions of this method. Each version of the WriteLine method can be used to output different types of data. (Chapter 3 describes overloaded methods in more detail.) Main should now look like this:

```
static void Main(string[] args)
{
    Console.WriteLine(
}
```

> Tip You can click the up and down arrows in the tip to scroll through the different overloads of WriteLine.

- 5. Type a closing parenthesis, ), followed by a semicolon, ;.

Main should now look like this:

```
static void Main(string[] args)
{
    Console.WriteLine();
}
```

- 6. Move the cursor, and type the string “Hello World”, including the quotation marks, between the left and right parentheses following the WriteLine method.

Main should now look like this:

```
static void Main(string[] args)
{
    Console.WriteLine("Hello World");
}
```

> Tip Get into the habit of typing matched character pairs, such as ( and ) and { and }, before filling in their contents. It’s easy to forget the closing character if you wait until after you’ve entered the contents.

## IntelliSense Icons

When you type a period after the name of a class, IntelliSense displays the name of every member of that class. To the left of each member name is an icon that depicts the type of member. Common icons and their types include the following:

| Icon | Meaning |
| :--- | :--- |
| ![icon] | method (discussed in Chapter 3) |
| ![icon] | property (discussed in Chapter 15, “Implementing Properties to Access Fields”) |
| class icon | class (discussed in Chapter 7) |
| struct icon | struct (discussed in Chapter 9, "Creating Value Types with Enumerations and Structures") |
| enum icon | enum (discussed in Chapter 9) |
| interface icon | interface (discussed in Chapter 13, "Creating Interfaces and Defining Abstract Classes") |
| delegate icon | delegate (discussed in Chapter 17, "Interrupting Program Flow and Handling Events") |
| extension method icon | extension method (discussed in Chapter 12, "Working with Inheritance") |

You will also see other IntelliSense icons appear as you type code in different contexts.

> **Note** You will frequently see lines of code containing two forward slashes followed by ordinary text. These are comments. They are ignored by the compiler but are very useful for developers because they help document what a program is actually doing. For example:
> Console.ReadLine(); // Wait for the user to press the Enter key
> The compiler skips all text from the two slashes to the end of the line. You can also add multiline comments that start with a forward slash followed by an asterisk (/*). The compiler skips everything until it finds an asterisk followed by a forward slash sequence (*/), which could be many lines lower down. You are actively encouraged to document your code with as many meaningful comments as necessary.

## Build and run the console application

- 1. On the Build menu, click Build Solution.

This action compiles the C# code, resulting in a program that you can run. The Output window appears below the Code and Text Editor window.

> **Tip** If the Output window does not appear, on the View menu, click Output to display it.

In the Output window, you should see messages similar to the following indicating how the program is being compiled:

```
---- Build started: Project: TextHello, Configuration: Debug x86 ----
CopyFilesToOutputDirectory:
TextHello -> C:\Users\John\My Documents\Microsoft Press\Visual CSharp Step By Step\
Chapter 1\TextHello\TextHello\bin\Debug\TextHello.exe
---- Build: 1 succeeded, or up-to-date, 0 failed, 0 skipped ----
```

If you have made some mistakes, they will appear in the Error List window. The following image shows what happens if you forget to type the closing quotation marks after the text Hello World in the WriteLine statement. Notice that a single mistake can sometimes cause multiple compiler errors.

![](img/463ad6792591f4a313df4fe3bda5f9d3_42_0.png)

> Tip You can double-click an item in the Error List window, and the cursor will be placed on the line that caused the error. You should also notice that Visual Studio displays a wavy red line under any lines of code that will not compile when you enter them.

If you have followed the previous instructions carefully, there should be no errors or warnings, and the program should build successfully.

> Tip There is no need to save the file explicitly before building because the Build Solution command automatically saves the file.

An asterisk after the file name in the tab above the Code and Text Editor window indicates that the file has been changed since it was last saved.

- 2. On the Debug menu, click Start Without Debugging.

A command window opens, and the program runs. The message “Hello World” appears, and then the program waits for you to press any key, as shown in the following graphic:

![](img/463ad6792591f4a313df4fe3bda5f9d3_43_0.png)

> **Note** The prompt “Press any key to continue . . .” is generated by Visual Studio: you did not write any code to do this. If you run the program by using the Start Debugging command on the Debug menu, the application runs, but the command window closes immediately without waiting for you to press a key.

- 3. Ensure that the command window displaying the program’s output has the focus, and then press Enter.

The command window closes, and you return to the Visual Studio 2010 programming environment.

- 4. In Solution Explorer, click the TextHello project (not the solution), and then click the Show All Files toolbar button on the Solution Explorer toolbar—this is the leftmost button on the toolbar in the Solution Explorer window.

Show All Files

![](img/463ad6792591f4a313df4fe3bda5f9d3_43_1.png)

Entries named bin and obj appear above the Program.cs file. These entries correspond directly to folders named bin and obj in the project folder (Microsoft Press\Visual CSharp Step by Step\Chapter 1\TextHello\TextHello). Visual Studio creates these folders when you build your application, and they contain the executable version of the program together with some other files used to build and debug the application.

- 5. In Solution Explorer, expand the bin entry.

Another folder named Debug appears.

> **Note** You might also see a folder called Release.

- 6. In Solution Explorer, expand the Debug folder.

Four more items appear, named TextHello.exe, TextHello.pdb, TextHello.vshost.exe, and TextHello.vshost.exe.manifest.

The file TextHello.exe is the compiled program, and it is this file that runs when you click Start Without Debugging on the Debug menu. The other files contain information that is used by Visual Studio 2010 if you run your program in Debug mode (when you click Start Debugging on the Debug menu).

## Using Namespaces

The example you have seen so far is a very small program. However, small programs can soon grow into much bigger programs. As a program grows, two issues arise. First, it is harder to understand and maintain big programs than it is to understand and maintain smaller programs. Second, more code usually means more names, more methods, and more classes. As the number of names increases, so does the likelihood of the project build failing because two or more names clash (especially when a program also uses third-party libraries written by developers who have also used a variety of names).

In the past, programmers tried to solve the name-clashing problem by prefixing names with some sort of qualifier (or set of qualifiers). This solution is not a good one because it’s not scalable; names become longer, and you spend less time writing software and more time typing (there is a difference) and reading and rereading incomprehensibly long names.

Namespaces help solve this problem by creating a named container for other identifiers, such as classes. Two classes with the same name will not be confused with each other if they live in different namespaces. You can create a class named Greeting inside the namespace named TextHello, like this:

```
namespace TextHello
{
    class Greeting
    {
        ...
    }
}
```

You can then refer to the Greeting class as TextHello.Greeting in your programs. If another developer also creates a Greeting class in a different namespace, such as NewNamespace, and installs it on your computer, your programs will still work as expected because they are using the TextHello.Greeting class. If you want to refer to the other developer’s Greeting class, you must specify it as NewNamespace.Greeting.
