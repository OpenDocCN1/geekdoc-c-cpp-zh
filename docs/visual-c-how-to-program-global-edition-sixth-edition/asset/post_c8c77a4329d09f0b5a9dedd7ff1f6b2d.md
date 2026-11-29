
> **Error-Prevention Tip 3.1**
> 
> When the compiler reports an error, the error may not be in the line indicated by the error message. First, check the line for which the error was reported. If that line does not contain syntax errors, check several preceding lines.

Line 2

```
// Text-displaying app.
```

is a single-line comment that describes the purpose of the app.

## 3.2.2 using Directive

Line 3

```
using System;
```

is a using directive that tells the compiler where to look for a class that's used in this app. A great strength of Visual C# is its rich set of predefined classes that you can reuse rather than “reinventing the wheel.” These classes are organized under namespaces—named collections of related classes. Collectively, .NET’s predefined namespaces are known as .NET Framework Class Library. Each using directive identifies a namespace containing classes that a C# app should be able to use. The using directive in line 3 indicates that this example intends to use classes from the System namespace, which contains the predefined Console class (discussed shortly) used in line 10, and many other useful classes.

> **Error-Prevention Tip 3.2**
> 
> Forgetting to include a using directive for a namespace that contains a class used in your app typically results in a compilation error, containing a message such as “The name ‘Console’ does not exist in the current context.” When this occurs, check that you provided the proper using directives and that the names in them are spelled correctly, including proper use of uppercase and lowercase letters. In the editor, when you hover over an error’s red squiggly line, Visual Studio displays a box containing the link “Show potential fixes.” If a using directive is missing, one potential fix shown is to add the using directive to your code—simply click that fix to have Visual Studio edit your code.

For each new .NET class we use, we indicate the namespace in which it’s located. This information is important, because it helps you locate descriptions of each class in the .NET documentation. A Web-based version of this documentation can be found at

```
https://msdn.microsoft.com/library/w0x762c2
```

This can also be accessed via the Help menu. You can click the name of any .NET class or method, then press the F1 key to get more information. Finally, you can learn about the contents of a given namespace by going to

```
https://msdn.microsoft.com/namespace
```

So

```
https://msdn.microsoft.com/System
```

takes you to namespace System's documentation.

## 3.2.3 Blank Lines and Whitespace

Line 4 is simply a blank line. Blank lines and space characters make code easier to read, and together with tab characters are known as whitespace. Space characters and tabs are known specifically as whitespace characters. Whitespace is ignored by the compiler.

## 3.2.4 Class Declaration

Line 5

```
class Welcome1
```

begins a class declaration for the class named Welcome1. Every app consists of at least one class declaration that's defined by you—the programmer. These are known as user-defined classes. The class keyword introduces a class declaration and is immediately followed by the class name (Welcome1). Keywords (also called reserved words) are reserved for use by C#.

### Class Name Convention

By convention, all class names begin with a capital letter and capitalize the first letter of each word they include (e.g., SampleClassName). This naming convention is known as camel case, because the uppercase letters stand out like a camel's humps. When the first letter is capitalized, it's known as Pascal Case. A class name is an identifier—a series of characters consisting of letters, digits and underscores (_) that does not begin with a digit and does not contain spaces. Some valid identifiers are Welcome1, _value and m_inputField1. The name 7button is not a valid identifier because it begins with a digit, and the name input Field is not a valid identifier because it contains a space. Normally, an identifier that does not begin with a capital letter is not the name of a class. C# is case sensitive—that is, uppercase and lowercase letters are distinct, so a1 and A1 are different (but both valid) identifiers. Keywords are always spelled with all lowercase letters. The complete list of C# keywords is shown in Fig. 3.2

- **Good Programming Practice 3.1**
- By convention, always begin a class name's identifier with a capital letter and start each subsequent word in the identifier with a capital letter.

- **Common Programming Error 3.2**
- C# is case sensitive. Not using the proper uppercase and lowercase letters for an identifier normally causes a compilation error.

- **Common Programming Error 3.3**
- Using a keyword as an identifier is a compilation error.

- The contextual keywords at the bottom of Fig. 3.2 can be used as identifiers outside the contexts in which they're keywords, but for clarity this is not recommended.

| Keywords and contextual keywords | | | | | |
|---|---|---|---|---|---|
| abstract | as | base | bool | break | byte |
| case | catch | char | checked | class | const |
| continue | decimal | default | delegate | do | double |
| else | enum | event | explicit | extern | false |
| finally | fixed | float | for | foreach | goto |
| if | implicit | in | int | interface | internal |
| is | lock | long | namespace | new | null |
| object | operator | out | override | params | private |
| protected | public | readonly | ref | return | sbyte |
| sealed | short | sizeof | stackalloc | static | string |
| struct | switch | this | throw | true | try |
| typeof | uint | ulong | unchecked | unsafe | ushort |
| using | virtual | void | volatile | while | |
| Contextual Keywords | | | | | |
| add | alias | ascending | async | await | by |
| descending | dynamic | equals | from | get | global |
| group | into | join | let | nameof | on |
| orderby | partial | remove | select | set | value |
| var | where | yield | | | |

Fig. 3.2 Keywords and contextual keywords.

### Class Declaration's File Name

A class declaration's file name is usually the class name followed by the .cs file-name extension, though this is not required. For our app, the file name is Welcome1.cs.

> **Good Programming Practice 3.2**
> 
> By convention, a file that contains a single class should have a name that's identical to the class name (plus the .cs extension) in both spelling and capitalization. This makes it easy to identify which file contains the class's declaration.

### Body of a Class Declaration

A left brace, { (in line 6 in Fig. 3.1), begins each class declaration's body. A corresponding right brace, } (in line 12), must end each class declaration. Lines 7–11 are indented. This indentation is a spacing convention. We define each spacing convention and other conventions that improve program clarity as Good Programming Practices.

> **Good Programming Practice 3.3**
> 
> Indent the entire body of each class declaration one "level" of indentation between the left and right braces that delimit the body of the class. This format emphasizes the class declaration's structure and makes it easier to read. You can let the IDE format your code by selecting Edit > Advanced > Format Document.

> **Good Programming Practice 3.4**
> 
> Set a convention for the indent size you prefer, then uniformly apply that convention. The Tab key may be used to create indents, but tab stops vary among text editors. Microsoft recommends four-space indents, which is the default in Visual Studio. Due to the limited width of code lines in print books, we use three-space indents—this reduces the number of code lines that wrap to a new line, making the code a bit easier to read. We show how to set the tab size in the Before You Begin section that follows the Preface.

> **Error-Prevention Tip 3.3**
> 
> Whenever you type an opening left brace, {, in your app, the IDE immediately inserts the closing right brace, }, then repositions the cursor between the braces so you can begin typing the body. This practice helps prevent errors due to missing braces.

> **Common Programming Error 3.4**
> 
> It's a syntax error if braces do not occur in matching pairs.

## 3.2.5 Main Method

Line 7

```
// Main method begins execution of C# app
```

is a comment indicating the purpose of lines 8–11. Line 8

```
static void Main()
```

is where the app begins execution—this is known as the entry point. The parentheses after the identifier Main indicate that it's a building block called a method. Class declarations normally contain one or more methods. Method names usually follow the same capitalization conventions used for class names. For each app, one of the methods in a class must be called Main (which is typically defined as shown in line 8); otherwise, the app will not execute. A method is able to perform a task and return a value when it completes its task. Keyword void (line 8) indicates that Main will not return a value after it completes its task. Later, we'll see that most methods do return values. You'll learn more about methods in Chapters 4 and 7. We discuss the contents of Main's parentheses in Chapter 8. For now, simply mimic Main's first line in your apps.

### Body of a Method Declaration

The left brace in line 9 begins the body of the method declaration. A corresponding right brace ends the body (line 11). Line 10 in the method body is indented between the braces.

> **Good Programming Practice 3.5**
> 
> Indent each method declaration's body statements one level of indentation between the left and right braces that define the body.

## 3.2.6 Displaying a Line of Text

Line 10

```
Console.WriteLine("Welcome to C# Programming!");
```
