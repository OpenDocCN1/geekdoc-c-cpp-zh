
![](img/57f8685d8b653269d84a489497e4dd61_71_0.png)

Figure 2-8 Filling in the Snippet template

You can identify snippets in the completion list by the torn paper icon. At this point, you can press the TAB key to complete the namespace keyword. Then press TAB again to produce a template where you can fill out the highlighted fields. Figure 2-8 shows the results of creating a namespace snippet by typing n and pressing TAB, TAB.

As shown in Figure 2-8, you would type in the Namespace name in the highlighted form field to replace MyNamespace, which is placeholder text. For templates with more fields, you would press the TAB key to move between fields. In the case of the namespace shown in Figure 2-8, there is only one field in the template to complete.

VB offers a couple of ways to add snippets: by typing prefixes or via a pick list. To see how VB snippets work, place your caret inside of the Module1 module, underneath End Main (not inside of the Main block). Type Su and press TAB, and notice that VS creates a Sub (method) along with a template containing a field for filling out the Sub snippet.

Another way to add VB snippets is to type a ? and press TAB. You'll receive a pick list, as shown in Figure 2-9. You can navigate this pick list to find the snippet you need, as classified in one of the folders. VB ships with many more built-in snippets than for C#.

Now that you know how to use snippets, let's move on to the different types of statements you can have in C# and VB and how snippets work with those statements.

![](img/57f8685d8b653269d84a489497e4dd61_71_1.png)

Figure 2-9 VB snippet pick list

## Coding Expressions and Statements

There are various types of statements you can write with both C# and VB, including assignment, method invocations, branching, and loops. We’ll start off by looking at primitive types, such as integers and strings, and then I’ll show how to build expressions and set values by programming assignments. Then you’ll learn about branching statements, such as if and switch in C# or the case statement in VB. Finally, you’ll learn about various loops, such as for and while. I describe these language features in general terms because they differ between C# and VB, but you’ll learn that the concepts are essentially the same.

Before writing any code, you should know how Intellisense works; it is an important productivity tool that reduces keystrokes for common coding scenarios.

### Making Intellisense Work for You

Previously, you saw how snippets work. Snippets use Intellisense to show a completion list. Intellisense is integrated into the VS editor, allowing you to complete statements with a minimum number of keystrokes. The following walkthrough shows you how to use Intellisense, as we add the following line to the Main method. Don’t type anything yet; just follow along to see how Intellisense works:

```
C#:
Console.WriteLine("Hello from Visual Studio 2010");
```

```
VB:
Console.WriteLine("Hello from Visual Studio 2010!")
```

The following steps show you how VS helps you save keystrokes:

- 1. Inside the braces of the `Main` method, type `c` and notice how the Intellisense window appears, with a list of all available identifiers that start with `c`. This list is called a completion list.
- 2. Type `o` and notice that the completion list filters all but those identifiers that begin with `co`.
- 3. Type `n` and you’ll see that the only identifier available is `Console`. This is what we want, and you only needed to type three characters to get there.
- 4. At this point most people press the ENTER or TAB key to let VS finish typing Console, but that is effectively a waste of a keystroke.

You know that there is a dot operator between Console and WriteLine, so go ahead and type the period character, which causes VS to display “Console.” in the editor and show you a new completion list that contains members of the Console class that you can now choose from.

**NOTE** So, I’ll admit that I spent a couple paragraphs trying to explain to you how to save a single keystroke, but that’s not the only thing you should get out of the explanation. The real value is in knowing that there are a lot of these detailed options available to increase your productivity. Every time you take advantage of a new VS option, you raise the notch of productivity just a little higher.

- 5. Now type write and notice that both Write and WriteLine appear in the completion list. Now type the letter I and notice that WriteLine is the only option left in the completion list.

**NOTE** If you’ve typed WriteLine a few times, you’ll notice that the completion list goes straight to WriteLine after a few characters, rather than just Write. This is because Intellisense remembers your most frequently used identifiers and will select them from the list first. If you continue to type, Intellisense will then highlight those identifiers with exact matches. Notice the checked option in Figure 2-10; Intellisense preselects most recently used members, showing that this behavior is turned on by default.

- 6. Save another keystroke and press the ( key to let VS finish the WriteLine method name.
- 7. At this point, you can finish typing the statement, resulting in a Main method that looks like this:

```
C#:
static void Main(string[] args)
{
    Console.WriteLine("Hello from Visual Studio 2010!");
}

VB:
Sub Main()
    Console.WriteLine("Hello from Visual Studio 2010!")
End Sub
```

If you’re a C# developer and want to change Intellisense options, open Tools | Options and select Text Editor | C# | Intellisense, and you’ll see the Intellisense options in Figure 2-10. This option isn’t available for VB.

![](img/57f8685d8b653269d84a489497e4dd61_74_0.png)

Figure 2-10 Intellisense options

Notice that there is a text box titled “Committed by typing the following characters,” which contains a set of characters that will cause VS to type the rest of the selected identifier in the completion list plus the character you typed. Referring back to Step 4, this is how you know that a period commits the current selection.

You now have a program that does something; it can print a message to the console. The next section will explain how you can run this program.

## Running Programs

In VS, you can run a program either with or without debugging. Debugging is the process of finding errors in your code. If you run with debugging, you’ll be able to set break points and step through code, as will be described in Chapter 6. Running without debugging allows you to run the application, avoiding any breakpoints that might have been set.

To run without debugging, either select Debug | Start Without Debugging or press CTRL+F5. This will run the Command Prompt window, where you’ll see the words “Hello from Visual Studio 2010!” or whatever you asked the computer to write, on the screen. The Command Prompt window will stay open until you press ENTER or close the window.

To run with debugging, either select Debug | Start Debugging or press F5. Because of the way the application is coded so far, the Command Prompt window will quickly run and close; you might miss it if you blink your eyes. To prevent this, you can add a Console.ReadKey statement below Console.WriteLine, which will keep the window open until you press any key. Here’s the updated Main method:

```csharp
static void Main(string[] args)
{
    Console.WriteLine("Hello from Visual Studio 2010!");
    Console.ReadKey();
}
```

```vb
Sub Main()
    Console.WriteLine("Hello from Visual Studio 2010!")
    Console.ReadKey()
End Sub
```

Pressing F5 will show “Hello from Visual Studio 2010!” on the Command Prompt window, just as when running without debugging.

To understand why there are two options, think about the difference between just running a program and debugging. If you run a program, you want it to stay open until you close it. However, if you are debugging a program, you have most likely set a breakpoint and will step through the code as you debug. When your debugging session is over, you want the program to close so that you can start coding again right away.

Now that you know how to add code to the Main method and run it, you can begin looking at the building blocks of algorithms, starting in the next section.

## Primitive Types and Expressions

The basic elements of any code you write will include primitive types and expressions, as explained in the following sections.

### Primitive Types

You can define variables in your programs whose type is one of the primitive types. Variables can hold values that you can read, manipulate, and write. There are different types of variables, and the type specifies what kind of data the variable can have. In .NET there are primitive types (aka built-in) and custom types. The custom types are types that you create yourself and are specific to the program you are writing. For example, if you are writing a program to manage the customers for your business, then you would create a type that could be used as the type of a variable for holding customer types. You’ll
