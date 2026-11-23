
You can compile this as usual using the command line. When you run the compiled executable, you can pass in arguments after the name of the program, as shown in this example:

```
ArgsExample /a /b /c
/a
/b
/c
```

## MORE ON COMPILING C# FILES

You have seen how to compile console applications using csc.exe, but what about other types of applications? Would you want to reference a class library? The full set of compilation options for the C# compiler is of course detailed in the MSDN documentation, but we list here the most important options.

To answer the first question, you can specify what type of file you want to create using the /target switch, often abbreviated as /t. You can be one of those shown in the following table.

| OPTION | OUTPUT |
|---|---|
| /t:exe | A console application (the default) |
| /t:library | A class library with a manifest |
| /t:module | A component without a manifest |
| /t:winexe | A Windows application (without a console window) |

If you want a nonexecutable file (such as a DLL) to be loadable by the .NET runtime, you must compile it as a library. If you compile a C# file as a module, no assembly will be created. Although modules cannot be loaded by the runtime, they can be compiled into another manifest using the /addmodule switch.

Another option we need to mention is /out. This allows you to specify the name of the output file produced by the compiler. If the /out option isn't specified, the compiler will base the name of the output file on the name of the input C# file, adding an extension according to the target type (for example, .exe for a Windows or console application or .dll for a class library). Note that the /out and /t, or /target, options must precede the name of the file you want to compile.

If you want to reference types in assemblies that aren't referenced by default, you can use the /reference or /r switch, together with the path and filename of the assembly. The following example demonstrates how you can compile a class library and then reference that library in another assembly. It consists of two files:

- The class library
- A console application, which will call a class in the library

The first file is called MathLibrary.cs and contains the code for your DLL. To keep things simple, it contains just one (public) class, MathLib, with a single method that adds two ints:

```
namespace Wrox
{
    public class MathLib
    {
        public int Add(int x, int y)
        {
            return x + y;
        }
    }
}
```

You can compile this C# file into a .NET DLL using the following command:

```
csc /t:library MathLibrary.cs
```

The console application, MathClient.cs, will simply instantiate this object and call its Add() method, displaying the result in the console window:

```
using System;

namespace Wrox
{
    class Client
    {
        public static void Main()
        {
            MathLib mathObj = new MathLib();
            Console.WriteLine(mathObj.Add(7,8));
        }
    }
}
```

code snippet MathClient.cs

You can compile this code using the /r switch to point at or reference the newly compiled DLL:

```
csc MathClient.cs /r:MathLibrary.dll
```

You can then run it as normal just by entering MathClient at the command prompt. This displays the number 15 — the result of your addition.

## CONSOLE I/O

By this point, you should have a basic familiarity with C#'s data types, as well as some knowledge of how the thread-of-control moves through a program that manipulates those data types. In this chapter, you have also used several of the Console class's static methods used for reading and writing data. Because these methods are so useful when writing basic C# programs, this section quickly reviews them in more detail.

To read a line of text from the console window, you use the Console.ReadLine() method. This will read an input stream (terminated when the user presses the Return key) from the console window and return the input string. There are also two corresponding methods for writing to the console, which you have already used extensively:

- Console.Write() — Writes the specified value to the console window.
- Console.WriteLine() — This does the same, but adds a newline character at the end of the output.

Various forms (overloads) of these methods exist for all the predefined types (including object), so in most cases you don't have to convert values to strings before you display them.

For example, the following code lets the user input a line of text and displays that text:

```
string s = Console.ReadLine();
Console.WriteLine(s);
```

Console.WriteLine() also allows you to display formatted output in a way comparable to C's printf() function. To use WriteLine() in this way, you pass in a number of parameters. The first is a string containing markers in curly braces where the subsequent parameters will be inserted into the text. Each marker contains a zero-based index for the number of the parameter in the following list. For example, {0} represents the first parameter in the list. Consider the following code:

```
int i = 10;
int j = 20;
Console.WriteLine("{0} plus {1} equals {2}", i, j, i + j);
```

This code displays:

```
10 plus 20 equals 30
```

You can also specify a width for the value, and justify the text within that width, using positive values for right-justification and negative values for left-justification. To do this, use the format {n,w}, where n is the parameter index and w is the width value:

```
int i = 940;
int j = 73;
Console.WriteLine("{0,4}+{1,4}\n --- \n{2,4}", i, j, i + j);
```

The result of this is:

```
940
+ 73
----
1013
```

Finally, you can also add a format string, together with an optional precision value. It is not possible to give a complete list of potential format strings because, as you will see in Chapter 9, “Strings and Regular Expressions,” you can define your own format strings. However, the main ones in use for the predefined types are shown in the following table.

| STRING | DESCRIPTION |
|---|---|
| C | Local currency format. |
| D | Decimal format. Converts an integer to base 10, and pads with leading zeros if a precision specifier is given. |
| E | Scientific (exponential) format. The precision specifier sets the number of decimal places (6 by default). The case of the format string (e or E) determines the case of the exponential symbol. |
| F | Fixed-point format; the precision specifier controls the number of decimal places. Zero is acceptable. |
| G | General format. Uses E or F formatting, depending on which is more compact. |
| N | Number format. Formats the number with commas as the thousands separators, for example 32,767.44. |
| P | Percent format. |
| X | Hexadecimal format. The precision specifier can be used to pad with leading zeros. |

Note that the format strings are normally case insensitive, except for e/E.

If you want to use a format string, you should place it immediately after the marker that gives the parameter number and field width, and separate it with a colon. For example, to format a decimal value as currency for the computer’s locale, with precision to two decimal places, you would use C2:

```
decimal i = 940.23m;
decimal j = 73.7m;
Console.WriteLine("{0:9.2C}+{1:9.2C}\n --- \n{2:9.2C}", i, j, i + j);
```

The output of this in U.S. currency is:

```
$940.23
+ $73.70
-------
$1,013.93
```

As a final trick, you can also use placeholder characters instead of these format strings to map out formatting. For example:

```
double d = 0.234;
Console.WriteLine("{0:#.00}", d);
```

This displays as .23, because the # symbol is ignored if there is no character in that place, and zeros will either be replaced by the character in that position if there is one or be printed as a zero.

## USING COMMENTS

The next topic — adding comments to your code — looks very simple on the surface, but can be complex.

### Internal Comments within the Source Files

As noted earlier in this chapter, C# uses the traditional C-type single-line ( / / ... ) and multiline ( /* ... */ ) comments:

```
// This is a singleline comment
/* This comment
 * spans multiple lines. */
```

Everything in a single-line comment, from the // to the end of the line, will be ignored by the compiler, and everything from an opening /* to the next */ in a multiline comment combination will be ignored. Obviously, you can't include the combination /* in any multiline comments, because this will be treated as the end of the comment.

It is actually possible to put multiline comments within a line of code:

```
Console.WriteLine(/* Here's a comment! */ "This will compile.");
```

Use inline comments with care because they can make code hard to read. However, they can be useful when debugging if, say, you temporarily want to try running the code with a different value somewhere:

```
DoSomething(Width, /*Height*/ 100);
```

Comment characters included in string literals are, of course, treated like normal characters:

```
string a = "/* This is just a normal string */";
```

## XML Documentation

In addition to the C-type comments, illustrated in the preceding section, C# has a very neat feature that we want to highlight: the ability to produce documentation in XML format automatically from special comments. These comments are single-line comments but begin with three slashes (///) instead of the usual two. Within these comments, you can place XML tags containing documentation of the types and type members in your code.

The tags in the following table are recognized by the compiler.

| TAG | DESCRIPTION |
|---|---|
| `<c>` | Marks up text within a line as code, for example `<c>int i = 10;</c>.` |
| `<code>` | Marks multiple lines as code. |
| `<example>` | Marks up a code example. |
| `<exception>` | Documents an exception class. (Syntax is verified by the compiler.) |
| `<include>` | Includes comments from another documentation file. (Syntax is verified by the compiler.) |
| `<list>` | Inserts a list into the documentation. |
| `<param>` | Marks up a method parameter. (Syntax is verified by the compiler.) |
| `<paramref>` | Indicates that a word is a method parameter. (Syntax is verified by the compiler.) |
| `<permission>` | Documents access to a member. (Syntax is verified by the compiler.) |
