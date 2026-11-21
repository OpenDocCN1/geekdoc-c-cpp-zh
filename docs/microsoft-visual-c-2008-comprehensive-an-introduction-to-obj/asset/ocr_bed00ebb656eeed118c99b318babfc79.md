In Figure 1-1, the line `public class FirstClass` contains the keyword `class`, which identifies `FirstClass` as a class. The reserved word `public` is an access modifier. Similar to the way an access modifier describes a method’s accessibility, when used with a class, the access modifier defines the circumstances under which the class can be accessed; public access is the most liberal type of access.

The simple program shown in Figure 1-1 has many pieces to remember. For now, you can use the program shown in Figure 1-3 as a shell, where you replace the identifier `AnyLegalClassName` with any legal class name, and the line `/**********/` with any statements that you want to execute.

```
```
public class AnyLegalClassName
{
    public static void Main()
    {
    /**********/;
    }
}
```
```

Figure 1-3 Shell program

# TWO TRUTHS AND A LIE: SELECTING IDENTIFIERS

+   1. In C#, an identifier must begin with an underscore, the at sign (@), or an uppercase letter.
+   2. An identifier can contain only letters or digits, not special characters such as #, $, or &.
+   3. An identifier cannot be a C# reserved keyword.

# ADDING COMMENTS TO A PROGRAM

As you can see, even the simplest C# program takes several lines of code and contains somewhat perplexing syntax. Large programs that perform many tasks include much more code. As you write longer programs, it becomes increasingly difficult to remember why you included steps and how you intended to use particular variables. Program comments are nonexecuting statements that you add to document a program. Programmers use comments to leave notes for themselves and for others who might read their programs in the future.

> NOTE As you work through this book, you should add comments as the first few lines of every program file. The comments should contain your name, the date, and the name of the program. Your instructor might want you to include additional comments.