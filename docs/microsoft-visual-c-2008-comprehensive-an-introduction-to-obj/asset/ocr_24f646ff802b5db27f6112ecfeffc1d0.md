programs; you will continue to use many of these methods throughout this book. However, your programs often will require custom methods that the creators of C# could not have expected. In this chapter, you will learn to write your own custom methods.

# »TWO TRUTHS AND A LIE: UNDERSTANDING METHODS

+   1. A method is an encapsulated series of statements that carry out a task.
+   2. Any class can contain an unlimited number of methods.
+   3. All the methods your programs will use have been written for you and stored in files.

The false statement is #3. As you write programs, you will want to write many of your own custom methods.

# WRITING METHODS WITH NO PARAMETERS AND NO RETURN VALUE

The output of the program in Figure 6-1 is simply the word “Hello”. Suppose you want to add three more lines of output to display a standard welcoming message when users execute your program. Of course, you can add three new WriteLine() statements to the existing program, but you also can create a method to display the three new lines.

There are two major reasons to create a method instead of adding three lines to the existing program:

+   » If you add a method call instead of three new lines, the Main() method will remain short and easy to follow. The Main() method will contain just one new statement that calls a method rather than three separate WriteLine() statements.

+   » More importantly, a method is easily reusable. After you create the welcoming method, you can use it in any program. In other words, you do the work once, and then you can use the method many times.

> »NOTE When you place code in a callable method instead of repeating the same code at several points in a program, you are avoiding code bloat—a colorful term that describes unnecessarily long or repetitive statements.

In C#, a method must include:

+   » A method declaration, which is also known as a method header or method definition

+   » An opening curly brace

+   » A method body, which is a block of statements that carry out the method’s work

+   » A closing curly brace