

the procedure to “fill” a ShowDog might require different food than that for a “plain” Dog. Older, non-object-oriented languages could not make such distinctions, but object-oriented languages can.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_32_0.png)

## Features of Object-Oriented Programming Languages

- 1. Object-oriented programs contain classes that describe the attributes and methods of objects.
- 2. Object-oriented programming languages support inheritance, which refers to the packaging of attributes and methods into logical units.
- 3. Object-oriented programming languages support polymorphism, which is the ability of a method to act appropriately based on the context.

The false statement is #2. Inheritance is the ability to extend classes to make more specific ones. Encapsulation refers to the packaging of attributes and methods.

## The C# Programming Language

The C# programming language was developed as an object-oriented and component-oriented language. It is part of Microsoft Visual Studio 2010, a package designed for developing applications that run on Windows computers. Unlike other programming languages, C# allows every piece of data to be treated as an object and to consistently employ the principles of object-oriented programming. C# provides constructs for creating components with properties, methods, and events, making it an ideal language for twenty-first-century programming, where building small, reusable components is more important than building huge, stand-alone applications.

If you have not programmed before, the difference between C# and other languages means little to you. However, experienced programmers will appreciate the thought that the developers of C# put into its features. For example:

- C# contains a GUI interface that makes it similar to Visual Basic, but C# is considered more concise than Visual Basic.
- C# is modeled after the C++ programming language, but is considered easier to learn. Some of the most difficult features to understand in C++ have been eliminated in C#.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_32_1.png)

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_32_2.png)

The C# programming language was standardized in 2002 by Ecma International. You can read or download this set of standards at www.ecma-international.org/publications/standards/Ecma-334.htm.

C# is very similar to Java, because Java was also based on C++. However, C# is more truly object-oriented. Unlike in Java, every piece of data in C# is an object, providing all data with increased functionality.

In Java, simple data types are not objects; therefore, they do not work with built-in methods. Additionally, in Java, data can only be passed to and from methods using a copy; C# omits this limitation. You will learn more in two later chapters: Introduction to Methods and Advanced Method Concepts.

## The C# Programming Language

- 1. The C# programming language was developed as an object-oriented and component-oriented language.
- 2. C# contains several features that make it similar to other languages such as Java and Visual Basic.
- 3. C# contains many advanced features, so the C++ programming language was created as a simpler version of the language.

> The false statement is #3. C# is modeled after the C++ programming language, but some of the most difficult to understand in C++ have been eliminated.

## Writing a C# Program That Produces Output

Some words appear in bold in Figure 1-1. These are C# keywords. A complete list of keywords appears in Table 1-1.

At first glance, even the simplest C# program involves a fair amount of confusing syntax. Consider the simple program in Figure 1-1. This program is written on seven lines, and its only task is to display “This is my first C# program” on the screen.

```
public class FirstClass
{
   public static void Main()
   {
      System.Console.WriteLine("This is my first C# program");
   }
}
```

Figure 1-1 FirstClass console application

The statement that does the actual work in this program is in the middle of the figure: System.Console.WriteLine("This is my first C# program");

The statement ends with a semicolon because all C# statements do.

The text “This is my first C# program” is a literal string of characters—that is, a series of characters that will be used exactly as entered. Any literal string in C# appears between double quotation marks.

The string “This is my first C# program” appears within parentheses because the string is an argument to a method, and arguments to methods always appear within parentheses. Arguments represent information that a method needs to perform its task. For example, if making an appointment with a dentist’s office was a C# method, you would write the following:

MakeAppointment("September 10", "2 p.m.");

Accepting and processing a dental appointment is a method that consists of a set of standard procedures. However, each appointment requires different information—the date and time—and this information can be considered the arguments of the MakeAppointment() method. If you make an appointment for September 10 at 2 p.m., you expect different results than if you make one for September 9 at 8 a.m. or December 25 at midnight. Likewise, if you pass the argument “Happy Holidays” to a method, you will expect different results than if you pass the argument “This is my first C# program”.

Within the statement System.Console.WriteLine("This is my first C# program");, the method to which you are passing the argument string “This is my first C# program” is named WriteLine(). The WriteLine() method displays output on the screen and positions the cursor on the next line, where additional output might be displayed subsequently.

Within the statement System.Console.WriteLine("This is my first C# program");, Console is a class that contains the WriteLine() method. Of course, not all classes have a WriteLine() method (for instance, you can not write a line to a computer’s mouse, an Automobile, or a Dog), but the creators of C# assumed that you frequently would want to display output on the screen at your terminal. For this reason, the Console class was created and endowed with the method named WriteLine(). Soon, you will create your own C# classes and endow them with your own methods.

Within the statement System.Console.WriteLine("This is my first C# program");, System is a namespace. A namespace is a construct that acts like a container to provide a way to group similar classes. To organize your classes, you can (and will) create your own namespaces. The System namespace, which is built into your C# compiler, holds commonly used classes.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_34_0.png)

Although a string can be an argument to a method, not all arguments are strings. In this book, you will see and write methods that accept many other types of data.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_34_1.png)

The Write() method is very similar to the WriteLine() method. With WriteLine(), the cursor is moved to the following line after the message is displayed. With Write(), the cursor does not advance to a new line; it remains on the same line as the output.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_34_2.png)

The C# programming language is case sensitive. Thus, WriteLine() refers to a completely different method than Write().

The dots (periods) in the statement System.Console.WriteLine("This is my first C# program"); are used to separate the names of the namespace, class, and method. You will use this same namespace-dot-class-dot-method format repeatedly in your C# programs.

In the FirstClass class in Figure 1-1, the WriteLine() statement appears within a method named Main(). Every executable C# application must contain a Main() method because that is the starting point for every program. As you continue to learn C# from this book, you will write applications that contain additional methods. You will also create classes that are not programs, and so do not need a Main() method.

Every method in C# contains a header and a body. A method header includes the method name and information about what will pass into and be returned from a method. A method body is contained within a pair of curly braces ({ }) and includes all the instructions executed by the method. The program in Figure 1-1 includes only one statement between the curly braces of the Main() method. Soon, you will write methods with many more statements. In Figure 1-1, the WriteLine() statement within the Main() method is indented within the curly braces. Although the C# compiler does not require such indentation, it is conventional and clearly shows that the WriteLine() statement lies within the Main() method.

For every opening curly brace ({) in a C# program, there must be a corresponding closing curly brace (}). The precise position of the opening and closing curly braces is not important to the compiler. For example, the method in Figure 1-2 executes exactly the same way as the one shown in Figure 1-1. The only difference is in the amount of whitespace used in the method. In general, whitespace is optional in C#. Whitespace is any combination of spaces, tabs, and carriage returns (blank lines). You use whitespace to organize your program code and make it easier to read; it does not affect your program. Usually, vertically aligning each pair of opening and closing curly braces and indenting the contents between them, as in Figure 1-1, makes your code easier to read than the format shown in Figure 1-2.

```
public static void Main(){System.Console.WriteLine
("This is my first C# program");}
```

Figure 1-2 A Main() method with little whitespace

