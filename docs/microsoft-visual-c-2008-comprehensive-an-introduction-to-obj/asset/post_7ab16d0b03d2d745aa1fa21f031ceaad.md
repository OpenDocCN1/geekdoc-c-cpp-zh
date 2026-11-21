
| abstract | float | return |
| :--- | :--- | :--- |
| as | for | sbyte |
| base | foreach | sealed |
| bool | goto | short |
| break | if | sizeof |
| byte | implicit | stackalloc |
| case | in | static |
| catch | int | string |
| char | interface | struct |
| checked | internal | switch |
| class | is | this |
| const | lock | throw |
| continue | long | true |
| decimal | namespace | try |
| default | new | typeof |
| delegate | null | uint |
| do | object | ulong |
| double | operator | unchecked |
| else | out | unsafe |
| enum | override | ushort |
| event | params | using |
| explicit | private | virtual |
| extern | protected | void |
| false | public | volatile |
| finally | readonly | while |
| fixed | ref | |

Table 1-1 C# reserved keywords

> NOTE The following identifiers have special meaning in C# but are not keywords: add, alias, get, global, partial, remove, set, value, where, and yield. For clarity, you should avoid using these words as your own identifiers.

A programming standard in C# is to begin class names with an uppercase letter and use other uppercase letters as needed to improve readability. Table 1-2 lists some valid and conventional class names you might use when creating classes in C#. Table 1-3 lists some class names that are valid, but unconventional; Table 1-4 lists some illegal class names.

> NOTE
You should follow established conventions for C# so that other programmers can interpret your code and follow your programming style. This book uses established C# programming conventions.

| Class Name | Description |
| :--- | :--- |
| Employee | Begins with an uppercase letter |
| FirstClass | Begins with an uppercase letter, contains no spaces, and has an initial uppercase letter that indicates the start of the second word |
| PushButtonControl | Begins with an uppercase letter, contains no spaces, and has an initial uppercase letter that indicates the start of all subsequent words |
| Budget2010 | Begins with an uppercase letter and contains no spaces |

Table 1-2 Some valid and conventional class names in C#

| Class Name | Description |
| :--- | :--- |
| employee | Begins with a lowercase letter |
| First_Class | Although legal, the underscore is not commonly used to indicate new words |
| Pushbuttoncontrol | No uppercase characters are used to indicate the start of a new word, making the name difficult to read |
| BUDGET2010 | Appears with all uppercase letters |
| Public | Although this identifier is legal because it is different from the keyword public, which begins with a lowercase “p,” the similarity could cause confusion |

Table 1-3 Some unconventional (though legal) class names in C#

| Class Name | Description |
| :--- | :--- |
| an employee | Space character is illegal |
| Push Button Control | Space characters are illegal |
| class | “class” is a reserved word |
| 2011Budget | Class names cannot begin with a digit |
| phone# | The # symbol is not allowed; identifiers consist of letters and digits |

Table 1-4 Some illegal class names in C#

In Figure 1-1, the line `public class FirstClass` contains the keyword `class`, which identifies `FirstClass` as a class. The reserved word `public` is an access modifier. Similar to the way an access modifier describes a method’s accessibility, when used with a class, the access modifier defines the circumstances under which the class can be accessed; public access is the most liberal type of access.

The simple program shown in Figure 1-1 has many pieces to remember. For now, you can use the program shown in Figure 1-3 as a shell, where you replace the identifier `AnyLegalClassName` with any legal class name, and the line `/**********/` with any statements that you want to execute.

```
public class AnyLegalClassName
{
    public static void Main()
    {
    /**********/;
    }
}
```

Figure 1-3 Shell program

## TWO TRUTHS AND A LIE: SELECTING IDENTIFIERS

- 1. In C#, an identifier must begin with an underscore, the at sign (@), or an uppercase letter.
- 2. An identifier can contain only letters or digits, not special characters such as #, $, or &.
- 3. An identifier cannot be a C# reserved keyword.

## ADDING COMMENTS TO A PROGRAM

As you can see, even the simplest C# program takes several lines of code and contains somewhat perplexing syntax. Large programs that perform many tasks include much more code. As you write longer programs, it becomes increasingly difficult to remember why you included steps and how you intended to use particular variables. Program comments are nonexecuting statements that you add to document a program. Programmers use comments to leave notes for themselves and for others who might read their programs in the future.

> NOTE As you work through this book, you should add comments as the first few lines of every program file. The comments should contain your name, the date, and the name of the program. Your instructor might want you to include additional comments.

Comments also can be useful when you are developing a program. If a program is not performing as expected, you can **comment out** various statements and subsequently run the program to observe the effect. When you comment out a statement, you turn it into a comment so that the compiler will ignore it. This approach helps you pinpoint the location of errant statements in malfunctioning programs.

There are three types of comments in C#:

- Line comments start with two forward slashes (//) and continue to the end of the current line. Line comments can appear on a line by themselves, or at the end of a line following executable code.
- Block comments start with a forward slash and an asterisk (/* ) and end with an asterisk and a forward slash (*/ ). Block comments can appear on a line by themselves, on a line before executable code, or after executable code. When a comment is long, block comments can extend across as many lines as needed.
- C# also supports a special type of comment used to create documentation from within a program. These comments, called **XML-documentation format comments**, use a special set of tags within angle brackets (<>). (XML stands for Extensible Markup Language.) You will learn more about this type of comment as you continue your study of C#.

> NOTE The forward slash (/) and the backslash (\\) characters often are confused, but they are distinct characters. You cannot use them interchangeably.

Figure 1-4 shows how comments can be used in code. The program covers 12 lines of type, yet only seven are part of the executable C# program, and the only line that actually *does* anything is the shaded one that displays “Message”.

```
public class ClassWithOneExecutingLine
/* This class has only one line that executes */
{
    public static void Main()
    {
        // The next line writes the message
        System.Console.WriteLine("Message"); // Comment
    }
/* This program serves
to demonstrate that a program
can "look" a lot longer than it really is */
```

Figure 1-4 Using comments within a program

## TWO TRUTHS AND A LIE: ADDING COMMENTS TO A PROGRAM

- 1. Line comments start with two forward slashes (//) and end with two backslashes (\\).
- 2. Block comments can extend across as many lines as needed.
- 3. XML-documentation format comments use a special set of tags within angle brackets (< >).

## ELIMINATING THE REFERENCE TO Out BY USING THE System NAMESPACE

A program can contain as many statements as you want. For example, the program in Figure 1-5 produces the three lines of output shown in Figure 1-6. A semicolon separates each program statement.

```csharp
public class ThreeLines
{
    public static void Main()
    {
        System.Console.WriteLine("Line one");
        System.Console.Out.WriteLine("Line two");
        System.Console.Out.WriteLine("Line three");
    }
}
```

Figure 1-5 A program that produces three lines of output

![](img/eb7f478c8faf5839c481ed4df6f56c8b_44_0.png)

Figure 1-6 Output of ThreeLines program

The program in Figure 1-5 shows a lot of repeated code—the phrase System.Console.Out.WriteLine appears three times. When you use the name of the object Out, you are indicating the console screen. However, Out is the default output object. That is, if you write System.Console.WriteLine("Hi"); without specifying a Console object, the message “Hi” goes to the default Console object, which is Out. Most C# programmers usually use the WriteLine() method without specifying the Out object.
