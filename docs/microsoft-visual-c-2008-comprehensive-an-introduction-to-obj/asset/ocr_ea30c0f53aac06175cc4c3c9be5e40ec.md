In the method header, the name of the method is Main(). All C# applications must include a method named Main(), and most C# applications will have additional methods with other names. When you execute a C# application, the Main() method always executes first.

NOTE: You will write many C# classes that do not contain a Main() method. However, all executable applications (runnable programs) must contain a Main() method.

NOTE: You also can write the Main() method header as public static int Main(), public static void Main(string[] args), or public static int Main(string[] args). You will learn more about these alternative forms of Main() at the end of this chapter.

# T T F
TWO TRUTHS AND A LIE: WRITING A C# PROGRAM THAT PRODUCES OUTPUT

+   1. Strings are information that methods need to perform their tasks.
+   2. The WriteLine() method displays output on the screen and positions the cursor on the next line, where additional output might be displayed.
+   3. Many methods such as WriteLine() have been created for you because the creators of C# assumed you would need them frequently.

# SELECTING IDENTIFIERS

Every method that you use within a C# program must be part of a class. To create a class, you use a class header and curly braces in much the same way you use a header and braces for a method within a class. When you write public class FirstClass, you are defining a class named FirstClass. A class name does not have to contain the word “Class” as FirstClass does. You can define a C# class using any identifier you need, as long as it meets the following requirements:

NOTE: In this book, all identifiers begin with a letter.

+   >> An identifier must begin with an underscore, the at sign (@), or a letter. (Letters include foreign-alphabet letters such as Π and Ω, which are contained in the set of characters known as Unicode.)
+   >> An identifier can contain only letters or digits, not special characters such as #, $, &.
+   >> An identifier cannot be a C# reserved keyword, such as public or class. Table 1-1 provides a complete list of reserved keywords. (Actually, you can use a keyword as an identifier if you precede it with an “at” sign, as in @class. This feature allows you to use code written in other languages that do not have the same set of reserved keywords. However, when you write original C# programs, you should not use the keywords as identifiers.)

NOTE: An identifier with an @ prefix is a verbatim identifier.