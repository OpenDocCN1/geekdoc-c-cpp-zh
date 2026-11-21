# You Do It

Now that you understand the basic framework of a program written in C#, you are ready to enter your first C# program into a text editor so you can compile and execute it. It is a tradition among programmers that the first program you write in any language produces “Hello, world!” as its output. You will create such a program now. To create a C# program, you can use the editor that is included as part of the Microsoft Visual Studio IDE. (The C# compiler, other language compilers, and many development tools also are contained in the IDE, which is where you build, test, and debug your C# application.) Alternatively, you can use any text editor. There are advantages to using the C# editor to write your programs, but using a plain text editor is simpler when you are getting started.

# Entering a Program into an Editor

To write your first C# program:

+   1. Start any text editor, such as Notepad, and open a new document, if necessary.
+   
+   2. Type the using statement and the header for the class:
+      using System;
+      public class Hello
+   
+   3. On the next two lines, type the class-opening and class-closing curly braces: {}. Many programmers type a closing brace as soon as they type the opening one to guarantee that they always type complete pairs.
+   
+   4. Between the class braces, insert a new line, type three spaces to indent, and write the Main() method header:
+      public static void Main()
+   
+   5. On the next two lines, type the opening and closing braces for the Main() method, indenting them about three spaces.
+   
+   6. Between the Main() method's braces, insert a new line and type six spaces so the next statement will be indented within the braces. Type the one executing statement in this program:
+      Console.WriteLine("Hello, world!");
+      Your code should look like Figure 1-11.