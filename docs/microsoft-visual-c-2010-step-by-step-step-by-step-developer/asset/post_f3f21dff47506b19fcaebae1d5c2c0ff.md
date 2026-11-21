
Before writing the code, examine the files listed in Solution Explorer, which Visual Studio 2010 has created as part of your project:

- **Solution 'TextHello'** This is the top-level solution file, of which there is one per application. If you use Windows Explorer to look at your Documents\Microsoft Press\Visual CSharp Step By Step\Chapter 1\TextHello folder, you'll see that the actual name of this file is TextHello.sln. Each solution file contains references to one or more project files.

- **TextHello** This is the C# project file. Each project file references one or more files containing the source code and other items for the project. All the source code in a single project must be written in the same programming language. In Windows Explorer, this file is actually called TextHello.csproj, and it is stored in the \Microsoft Press\Visual CSharp Step By Step\Chapter 1\TextHello\TextHello folder under your Documents folder.

- **Properties** This is a folder in the TextHello project. If you expand it, you will see that it contains a file called AssemblyInfo.cs. AssemblyInfo.cs is a special file that you can use to add attributes to a program, such as the name of the author, the date the program was written, and so on. You can specify additional attributes to modify the way in which the program runs. Learning how to use these attributes is outside the scope of this book.

- **References** This is a folder that contains references to compiled code that your application can use. When code is compiled, it is converted into an assembly and given a unique name. Developers assemble utilities to package useful bits of code they have written so that they can distribute it to other developers who might want to use the code in their applications. Many of the features that you will be using when writing applications using this book make use of assemblies provided by Microsoft with Visual Studio 2010.

- **App.config** This is the application configuration file. You can specify settings that your application can use at runtime to modify its behavior, such as the version of the .NET Framework to use to run the application. You will learn more about this file in later chapters in this book.

- **Program.cs** This is a C# source file and is the one currently displayed in the Code and Text Editor window when the project is first created. You will write your code for the console application in this file. It also contains some code that Visual Studio 2010 provides automatically, which you will examine shortly.

## Writing Your First Program

The Program.cs file defines a class called Program that contains a method called Main. All methods must be defined inside a class. You will learn more about classes in Chapter 7, “Creating and Managing Classes and Objects.” The Main method is special—it designates the program’s entry point. It must be a static method. (You will look at methods in detail in Chapter 3, “Writing Methods and Applying Scope,” and Chapter 7 describes static methods.)

**Important** C# is a case-sensitive language. You must spell Main with a capital M.

In the following exercises, you write the code to display the message “Hello World” in the console; you build and run your Hello World console application; and you learn how namespaces are used to partition code elements.

### Write the code by using Microsoft IntelliSense

- 1. In the Code and Text Editor window displaying the Program.cs file, place the cursor in the Main method immediately after the opening brace, {, and then press Enter to create a new line. On the new line, type the word Console, which is the name of a built-in class. As you type the letter C at the start of the word Console, an IntelliSense list appears. This list contains all of the C# keywords and data types that are valid in this context. You can either continue typing or scroll through the list and double-click the Console item with the mouse. Alternatively, after you have typed Con, the IntelliSense list automatically homes in on the Console item and you can press the Tab or Enter key to select it.

Main should look like this:

```
static void Main(string[] args)
{
    Console
}
```

> **Note** Console is a built-in class that contains the methods for displaying messages on the screen and getting input from the keyboard.

- 2. Type a period immediately after Console. Another IntelliSense list appears, displaying the methods, properties, and fields of the Console class.

- 3. Scroll down through the list, select WriteLine, and then press Enter. Alternatively, you can continue typing the characters W, r, i, t, e, L until WriteLine is selected, and then press Enter.

The IntelliSense list closes, and the word WriteLine is added to the source file. Main should now look like this:

```
static void Main(string[] args)
{
    Console.WriteLine
}
```

- 4. Type an opening parenthesis, (. Another IntelliSense tip appears.

This tip displays the parameters that the WriteLine method can take. In fact, WriteLine is an overloaded method, meaning that the Console class contains more than one method named WriteLine—it actually provides 19 different versions of this method. Each version of the WriteLine method can be used to output different types of data. (Chapter 3 describes overloaded methods in more detail.) Main should now look like this:

```
static void Main(string[] args)
{
    Console.WriteLine(
}
```

![](img/d9ef2aad03011fc9c19e1bfdac39751d_40_0.png)

> **Tip** You can click the up and down arrows in the tip to scroll through the different overloads of WriteLine.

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

![](img/d9ef2aad03011fc9c19e1bfdac39751d_40_1.png)

> **Tip** Get into the habit of typing matched character pairs, such as ( and ) and { and }, before filling in their contents. It’s easy to forget the closing character if you wait until after you’ve entered the contents.

### IntelliSense Icons

When you type a period after the name of a class, IntelliSense displays the name of every member of that class. To the left of each member name is an icon that depicts the type of member. Common icons and their types include the following:

| Icon | Meaning |
|---|---|
| [Icon] | method (discussed in Chapter 3) |
| [Icon] | property (discussed in Chapter 15, “Implementing Properties to Access Fields”) |

| Icon | Meaning |
|---|---|
| | class (discussed in Chapter 7) |
| | struct (discussed in Chapter 9, “Creating Value Types with Enumerations and Structures”) |
| | enum (discussed in Chapter 9) |
| | interface (discussed in Chapter 13, “Creating Interfaces and Defining Abstract Classes”) |
| | delegate (discussed in Chapter 17, “Interrupting Program Flow and Handling Events”) |
| | extension method (discussed in Chapter 12, “Working with Inheritance”) |

You will also see other IntelliSense icons appear as you type code in different contexts.

> **Note** You will frequently see lines of code containing two forward slashes followed by ordinary text. These are comments. They are ignored by the compiler but are very useful for developers because they help document what a program is actually doing. For example:
> Console.ReadLine(); // Wait for the user to press the Enter key
> The compiler skips all text from the two slashes to the end of the line. You can also add multiline comments that start with a forward slash followed by an asterisk (/*). The compiler skips everything until it finds an asterisk followed by a forward slash sequence (*/), which could be many lines lower down. You are actively encouraged to document your code with as many meaningful comments as necessary.

### Build and run the console application

- 1. On the Build menu, click Build Solution.

This action compiles the C# code, resulting in a program that you can run. The Output window appears below the Code and Text Editor window.

> **Tip** If the Output window does not appear, on the View menu, click Output to display it.
