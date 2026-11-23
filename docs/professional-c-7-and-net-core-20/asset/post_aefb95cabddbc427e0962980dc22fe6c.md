
## UNDERSTANDING THE MAIN METHOD

As described at the beginning of this chapter, C# programs start execution at a method named Main. Depending on the execution environment there are different requirements.

- Have a static modifier applied
- Be in a class with any name
- Return a type of int or void

Although it is common to specify the public modifier explicitly—because by definition the method must be called from outside the program—it doesn’t actually matter what accessibility level you assign to the entry-point method; it will run even if you mark the method as private.

The examples so far have shown only the Main method without any parameters. However, when the program is invoked, you can get the CLR to pass any command-line arguments to the program by including a parameter. This parameter is a string array, traditionally called args (although C# accepts any name). The program can use this array to access any options passed through the command line when the program is started.

The following example loops through the string array passed in to the Main method and writes the value of each option to the console window (code file ArgumentsSample/Program.cs):

```
using System;
namespace Wrox
{
    class Program
    {
        static void Main(string[] args)
        {
            for (int i = 0; i < args.Length; i++)
            {
                Console.WriteLine(args[i]);
            }
        }
    }
}
```

For passing arguments to the program when running the application from Visual Studio 2017, you can define the arguments in the Debug section of the project properties as shown in Figure 2-1. Running the application reveals the result to show all argument values to the console.

When you run the application from the command line using the .NET Core CLI tools, you just need to supply the arguments following the dotnet run command:

```
dotnet run arg1 arg2 arg3
```

In case you want to supply parameters that are in conflict with the arguments of the dotnet run command, you can add two dashes (--) before supplying the arguments of the program:

```
dotnet run -- arg1 arg2 arg3
```

![](img/f39ef1cbdb002552be11a83e02969baf_133_0.png)

FIGURE 2-1

## USING COMMENTS

The next topic—adding comments to your code—looks very simple on the surface, but it can be complex. Comments can be beneficial to other developers who may look at your code. Also, as you will see, you can use comments to generate documentation of your code for other developers to use.

### Internal Comments Within the Source Files

As noted earlier in this chapter, C# uses the traditional C-type single-line (// . . ) and multiline (/* . . */) comments:

```
// This is a single-line comment
/* This comment
spans multiple lines. */
```

Everything in a single-line comment, from the // to the end of the line, is ignored by the compiler, and everything from an opening /* to the next */ in a multiline comment combination is ignored. Obviously, you can’t include the combination /* in any multiline comments, because this will be treated as the end of the comment.

It is possible to put multiline comments within a line of code:

```
Console.WriteLine(/* Here's a comment! */ "This will compile.");
```

Use inline comments with care because they can make code hard to read. However, they can be useful when debugging if, for example, you temporarily want to try running the code with a different value somewhere:

```
//DoSomething(Width, /*Height*/ 100);
```

Comment characters included in string literals are, of course, treated like normal characters:

```
string s = /* "This is just a normal string */ ";
```

## XML Documentation

In addition to the C-type comments, illustrated in the preceding section, C# has a very neat feature: the capability to produce documentation in XML format automatically from special comments. These comments are single-line comments, but they begin with three slashes (///) instead of the usual two. Within these comments, you can place XML tags containing documentation of the types and type members in your code.

The tags in the following table are recognized by the compiler.

| TAG | DESCRIPTION |
| --- | --- |
| <c> | Marks up text within a line as code—for example, <c>int i = 10;</c>. |
| <code> | Marks multiple lines as code. |
| <example> | Marks up a code example. |
| <exception> | Documents an exception class. (Syntax is verified by the compiler.) |
| <include> | Includes comments from another documentation file. (Syntax is verified by the compiler.) |
| <list> | Inserts a list into the documentation. |
| <para> | Gives structure to text. |
| <param> | Marks up a method parameter. (Syntax is verified by the compiler.) |
| <paramref> | Indicates that a word is a method parameter. (Syntax is verified by the compiler.) |
| <permission> | Documents access to a member. (Syntax is verified by the compiler.) |
| <remarks> | Adds a description for a member. |
| <returns> | Documents the return value for a method. |
| <see> | Provides a cross-reference to another parameter. (Syntax is verified by the compiler.) |
| <seealso> | Provides a "see also" section in a description. (Syntax is verified by the compiler.) |
| <summary> | Provides a short summary of a type or member. |
| <typeparam> | Describes a type parameter in the comment of a generic type. |
| <typeparamref> | Provides the name of the type parameter. |
| <value> | Describes a property. |

Add some XML comments to the Calculator.cs file from the previous section. You add a <summary> element for the class and for its Add method, and a <returns> element and two <param> elements for the Add method:

```
// MathLib.cs
namespace Wrox.MathLib
{
    /// <summary>
    /// Wrox.MathLib.Calculator class.
    /// Provides a method to add two doubles.
    /// </summary>
    public class Calculator
    {
        /// <summary>
        /// The Add method allows us to add two doubles.
        /// </summary>
        /// <param name="x">First number to add.</param>
        /// <param name="y">Second number to add.</param>
        /// <returns>Result of the addition (double).</returns>
        public static double Add(double x, double y) => x + y;
    }
}
```

## UNDERSTANDING C# PREPROCESSOR DIRECTIVES

Besides the usual keywords, most of which you have now encountered, C# also includes a number of commands that are known as preprocessor directives. These commands are never actually translated to any commands in your executable code, but they affect aspects of the compilation process. For example, you can use preprocessor directives to prevent the compiler from compiling certain portions of your code. You might do this if you are planning to release two versions of it—a basic version and an enterprise version that will have more features. You could use preprocessor directives to prevent the compiler from compiling code related to the additional features when you are compiling the basic version of the software. In another scenario, you might have written bits of code that are intended to provide you with debugging information. You probably don't want those portions of code compiled when you actually ship the software.

The preprocessor directives are all distinguished by beginning with the # symbol.

> NOTE C++ developers will recognize the preprocessor directives as something that plays an important part in C and C++. However, there aren’t as many preprocessor directives in C#, and they are not used as often. C# provides other mechanisms, such as custom attributes, that achieve some of the same effects as C++ directives. Also, note that C# doesn’t actually have a separate preprocessor in the way that C++ does. The so-called preprocessor directives are actually handled by the compiler. Nevertheless, C# retains the name preprocessor directive because these commands give the impression of a preprocessor.

The following sections briefly cover the purposes of the preprocessor directives.

### #define and #undef

#define is used like this:

```
#define DEBUG
```
