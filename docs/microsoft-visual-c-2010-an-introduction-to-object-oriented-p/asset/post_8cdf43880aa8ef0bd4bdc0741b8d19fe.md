
The method header for the Main() method contains four words. Three of these words are keywords. In the method header public static void Main(), the word public is an access modifier. When used in a method header, an access modifier defines the circumstances under which the method can be accessed. The access modifier public indicates that other classes may use this method. On the other hand, the access modifier private indicates that other classes cannot use the method; the method is exclusively used for internal purposes within the class where it is defined.

If you do not use an access modifier within a method header, then by default the method is private. You will learn more about public and private access modifiers later in this book.

In the English language, the word static means “showing little change” or “stationary.” In C#, the reserved keyword static has a related meaning. It indicates that the Main() method will be executed through a class—not by a variety of objects. It means that you do not need to create an object of type FirstClass to use the Main() method defined within FirstClass. In C#, you will create many nonstatic methods within classes that are executed by objects. For example, you might create a Display() method in an Automobile class that you use to display an Automobile’s attributes. If you create 100 Automobile objects, the Display() method will operate differently and appropriately for each object, displaying different makes, models, and colors of Automobiles. (Programmers would say a non-static method is “invoked” by each instance of the object.) However, a static method does not require an object to be used to invoke it. You will learn the mechanics of how static and nonstatic methods differ later in this book.

In English, the word void means empty or having no effect. When the keyword void is used in the Main() method header, it does not indicate that the Main() method is empty, or that it has no effect, but rather that the method does not return any value when called. You will learn more about methods that return values (and do affect other methods) when you study methods in greater detail.

In the method header, the name of the method is Main(). Main() is not a C# keyword, but all C# applications must include a method named Main(), and most C# applications will have additional methods with other names. Recall that when you execute a C# application, the Main() method always executes first. Classes that contain a Main() method are application classes. Classes that do not contain a Main() method are non-application classes. Non-application classes provide support for other classes.

Watch the video The Parts of a C# Program.

Applications are executable. Programmers say executable programs that have been translated into machine language are runnable. This distinguishes them from classes that are not programs and from files that have not yet been translated into an executable format.

## Writing a C# Program That Produces Output

- Strings are information that methods need to perform their tasks.
- The WriteLine() method displays output on the screen and positions the cursor on the next line, where additional output might be displayed.
- Many methods such as WriteLine() have been created for you because the creators of C# assumed you would need them frequently.

The false statement is #1. Strings are literal values represented between quotation marks. Arguments represent information that a method needs to perform its task. Although an argument might be a string, not all arguments are strings.

## Selecting Identifiers

Every method that you use within a C# program must be part of a class. To create a class, you use a class header and curly braces in much the same way you use a header and braces for a method within a class. When you write public class FirstClass, you are defining a class named FirstClass. A class name does not have to contain the word “Class” as FirstClass does; as a matter of fact, most class names you create will not contain “Class.” You can define a C# class using any identifier you need, as long as it meets the following requirements:

In this book, all identifiers begin with a letter.

- An identifier must begin with an underscore, the “at” sign (@), or a letter. (Letters include foreign-alphabet letters such as Π and Ω, which are contained in the set of characters known as Unicode.)

You will learn more about Unicode in the next chapter.

- An identifier can contain only letters, digits, underscores, and the “at” sign. An identifier cannot contain spaces or any other punctuation or special characters such as #, $, or &.

An identifier with an @ prefix is a verbatim identifier.

- An identifier cannot be a C# reserved keyword, such as public or class. Table 1-1 provides a complete list of reserved keywords. (Actually, you can use a keyword as an identifier if you precede it with an “at” sign, as in @class. This feature allows you to use code written in other languages that do not have the same set of reserved keywords. However, when you write original C# programs, you should not use the keywords as identifiers.)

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

> The following identifiers have special meaning in C# but are not keywords: add, alias, get, global, partial, remove, set, value, where, and yield. For clarity, you should avoid using these words as your own identifiers.

A programming standard in C# is to begin class names with an uppercase letter and use other uppercase letters as needed to improve readability. Table 1-2 lists some valid and conventional class names you might use when creating classes in C#. Table 1-3 lists some class names that are valid, but unconventional; Table 1-4 lists some illegal class names.

You should follow established conventions for C# so that other programmers can interpret and follow your programs. This book uses established C# programming conventions.

| Class Name | Description |
| :--- | :--- |
| Employee | Begins with an uppercase letter |
| FirstClass | Begins with an uppercase letter, contains no spaces, and has an initial uppercase letter that indicates the start of the second word |
| PushButtonControl | Begins with an uppercase letter, contains no spaces, and has an initial uppercase letter that indicates the start of all subsequent words |
| Budget2012 | Begins with an uppercase letter and contains no spaces |

Table 1-2 Some valid and conventional class names in C#

| Class Name | Description |
| :--- | :--- |
| employee | Unconventional as a class name because it begins with a lowercase letter |
| First_Class | Although legal, the underscore is not commonly used to indicate new words in class names |
| Pushbuttoncontrol | No uppercase characters are used to indicate the start of a new word, making the name difficult to read |
| BUDGET2013 | Unconventional as a class name because it contains all uppercase letters |
| Public | Although this identifier is legal because it is different from the keyword public, which begins with a lowercase "p," the similarity could cause confusion |

Table 1-3 Some unconventional (though legal) class names in C#

| Class Name | Description |
| :--- | :--- |
| an employee | Space character is illegal |
| Push Button Control | Space characters are illegal |
| class | "class" is a reserved word |
| 2011Budget | Class names cannot begin with a digit |
| phone# | The # symbol is not allowed; identifiers consist of letters, digits, underscores, or @ |

Table 1-4 Some illegal class names in C#
