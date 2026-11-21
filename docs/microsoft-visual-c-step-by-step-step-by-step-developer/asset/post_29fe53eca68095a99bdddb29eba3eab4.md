
- In the Code and Text Editor window displaying the Program.cs file, place the cursor in the Main method, immediately after the curly brace ({) on the line below the static void Main(string[] args) statement. Press Enter to create a new line.

- On the new line, type the word Console. The Console class is provided by the assemblies referenced by your application. This class contains several methods for displaying messages in the console window and reading input from the keyboard, not just the WriteLine method.

As you type the letter C at the start of the word Console, an IntelliSense list appears. This list contains all the C# keywords and data types that are valid in this context. You can either continue typing or scroll through the list and double-click the Console item with the mouse. Alternatively, after you've typed Cons, the IntelliSense list automatically homes in on the Console item, and you can press the Tab or Enter key to select it.

![](img/9e8943a8ec32fe260d556824a524bdf0_47_0.png)

- Type a period immediately following Console.

Another IntelliSense list appears, displaying the methods, properties, and fields of the Console class.

![](img/9e8943a8ec32fe260d556824a524bdf0_48_0.png)

- Scroll down through the list, select WriteLine, and press Enter. Alternatively, press the Tab key to select the default method. (The default method is one that’s most commonly used.)

The IntelliSense list closes, and the word WriteLine is added to the source file. The new statement should look like this:

```
Console.WriteLine
```

- Type ( if an open parenthesis hasn’t already been added. Another IntelliSense tip will appear.

This tip displays the parameters that the WriteLine method can take. WriteLine is an overloaded method, meaning the Console class contains more than one method named WriteLine. In fact, it provides 18 different versions of this method. You can use each version of the WriteLine method to output different types of data. (Chapter 3 describes overloaded methods in more detail.) The new statement should now look like this:

```
Console.WriteLine(
```

Tip You can select the up and down arrows in the tip to scroll through the different overloads of WriteLine.

- Type ); and the statement should now look like this:

```
Console.WriteLine();
```

- Move the cursor and type the string "Hello YourName" (including the quotation marks) between the left and right parentheses following the WriteLine method.

The statement now look like this:

```
Console.WriteLine("Hello YourName");
```

Tip Get into the habit of typing matched character pairs, such as parentheses ( and ) and curly braces { and } before filling in their contents. It's easy to forget the closing character if you wait until after you've entered the contents.

### IntelliSense icons

When you type a period after the name of a class, IntelliSense displays the name of every member of that class. To the left of each member name is an icon that depicts the type of member. Common icons and their types include the following:

| Icon | Meaning |
|---|---|
| | Method (discussed in Chapter 3) |
| | Class (discussed in Chapter 7) |
| | Struct (discussed in Chapter 9) |
| | Enum (discussed in Chapter 9) |
| | Extension method (discussed in Chapter 12, “Working with inheritance”) |
| | Interface (discussed in Chapter 13, “Creating interfaces and defining abstract classes”) |
| | Delegate (discussed in Chapter 17, “Introducing generics”) |
| | Event (discussed in Chapter 17) |
| {} | Namespace (discussed in the next section of this chapter) |

You'll also see other IntelliSense icons appear as you type code in different contexts.

- Open the Build menu and select Build Solution.

This compiles the C# code, resulting in a program that you can run. The Output window appears below the Code and Text Editor window.

> Tip If the Output window does not appear, select Output on the View menu to display it.

In the Output window, you should see messages similar to the following, indicating how the program is being compiled:

```
Build started...
1>------ Build started: Project: TestHello, Configuration: Debug Any CPU ------
1>TestHello > C:\Users\student\Documents\Microsoft Press\VCSBS\Chapter 1\TestHello\TestHello\bin\Debug\net6.0\TestHello.dll
1>TestHello -> C:\Users\student\Documents\Microsoft Press\VCSBS\Chapter 1\TestHello\TestHello\bin\Debug\net6.0\TestHello.dll
========== Build: 1 succeeded, 0 failed, 0 up-to-date, 0 skipped ==========
```

If you made any mistakes, they'll be reported in the Error List window. The following image shows what happens if you forget to type the closing quotation marks after the text Hello World in the WriteLine statement. Notice that a single mistake can sometimes cause multiple compiler errors.

![](img/9e8943a8ec32fe260d556824a524bdf0_50_0.png)

> Tip Notice that Visual Studio displays a wavy red line under any lines of code that will not compile when you enter them. To go directly to the line that caused the error, double-click an item in the Error List window.

If you've followed the previous instructions carefully, there should be no errors or warnings, and the program should build successfully.

> Tip There's no need to save the file explicitly before building because the Build Solution command automatically saves it. An asterisk after the file name in the tab above the Code and Text Editor window indicates that the file has been changed since it was last saved.

- On the Debug menu, select Start Without Debugging.

A command window opens, and the program runs. The messages “Hello World!” and “Hello YourName” appear. The program now waits for you to press any key.

![](img/9e8943a8ec32fe260d556824a524bdf0_51_0.png)

> Note The “Press any key to continue” prompt is generated by Visual Studio. You didn’t write any code to do this. If you run the program by using the Start Debugging command on the Debug menu, the application runs, but the command window closes immediately without waiting for you to press a key.

- Ensure that the command window displaying the program’s output is currently active, and press Enter.

The command window closes, and you return to the Visual Studio 2022 programming environment.

- In Solution Explorer, select the **TestHello** project (not the solution). Then, on the Solution Explorer toolbar, select the **Show All Files** button.

![](img/9e8943a8ec32fe260d556824a524bdf0_52_0.png)

Entries named *bin* and *obj* appear above the Program.cs file. These entries correspond directly to folders named *bin* and *obj* in the project folder (Microsoft Press\CSBS\Chapter 1\TestHello\TestHello). Visual Studio creates these folders when you build your application; they contain the executable version of the program and some other files used to build and debug the application.

- In Solution Explorer, expand the **bin** entry.

A folder named **Debug** appears.

- In Solution Explorer, expand the **Debug** folder.

Several more items appear, including a file named TestHello.exe. This is the compiled program, which is the file that executes the program in debug mode. The other files contain information used by Visual Studio 2022 if you run your program in debug mode (when you select Start Debugging on the Debug menu).

You can also create a release build of an application. This build doesn’t include the debugging information and is more compact (and probably quicker when it runs). When you’ve successfully built and tested an application, you build a release version and deploy it to your users. You create a release version by selecting the Release configuration in the Visual Studio toolbar and then using the Build Solution command from the Build menu.

![](img/9e8943a8ec32fe260d556824a524bdf0_53_0.png)

![](img/9e8943a8ec32fe260d556824a524bdf0_53_1.png)

## Using namespaces

The example you've seen so far is a very small program. However, small programs can soon grow into much bigger programs. As a program grows, two issues arise:

- It's harder to understand and maintain big programs than it is to understand and maintain smaller ones.

- More code usually means more classes, with more methods, requiring you to keep track of more names. As the number of names increases, so does the likelihood that the project build will fail because two or more names clash. For example, you might try to create two classes with the same name. The situation becomes more complicated when a program references assemblies written by other developers who have also used a variety of names.

In the past, programmers tried to solve the name-clashing problem by prefixing names with some sort of qualifier or set of qualifiers. Using prefixes as qualifiers is not a good solution, however, because it's not scalable. Names become longer, you spend less time writing software and more time typing (there is a difference), and you spend too much time reading and rereading incomprehensibly long names.
