Even if you are confident that you can remember to do this all the time, typing all those double backslashes can prove annoying. Fortunately, C# gives you an alternative. You can prefix a string literal with the at character (@) and all the characters after it are treated at face value; they aren’t interpreted as escape sequences:

```
string filepath = @"C:\ProcSharp\First.cs";
```

This even enables you to include line breaks in your string literals:

```
string jabberwocky = @"Twas brillig and the slithy toves
Did gyre and gimble in the wabe.;"
```

In this case, the value of jabberwocky would be this:

```
'Twas brillig and the slithy toves
Did gyre and gimble in the wabe.
```

C# defines a string interpolation format that is marked by the $ prefix. You’ve previously seen this prefix in the section “Working with Variables.” You can change the earlier code snippet that demonstrated string concatenation to use the string interpolation format. Prefixing a string with $ enables you to put curly braces into the string that contains a variable—or even a code prefix expression. The result of the variable or code expression is put into the string at the position of the curly braces:

```
public static void Main()
{
    string s1 = "a string";
    string s2 = "s1";
    Console.WriteLine($"{s1} is {s1}");
    Console.WriteLine($"{s2} is {s2}");
    s1 = "another string";
    Console.WriteLine($"{s1} is now {s2}");
    Console.WriteLine($"{s2} is now {s1}");
}
```

> **NOTE** Note Strings and the features of string interpolation are covered in detail in Chapter 9, “Strings and Regular Expressions.”

# CONTROLLING PROGRAM FLOW

This section looks at the real nuts and bolts of the language: the statements that allow you to control the flow of your program rather than execute every line of code in the order it appears in the program.

# Conditional Statements

Conditional statements enable you to branch your code depending on whether certain conditions are met or what the value of an expression is. C# has two constructs for branching code: the if statement, which tests whether a specific condition is met, and the switch statement, which compares an expression with several different values.

# The if Statement

For conditional branching, C# inherits the C and C++ if..else construct. The syntax should be fairly intuitive for anyone who has done any programming with a procedural language:

```
if (condition)
    statement(s)
else
    statement(s)
```