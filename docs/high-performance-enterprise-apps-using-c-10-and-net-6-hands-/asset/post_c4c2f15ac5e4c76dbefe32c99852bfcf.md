
### Answers

- 1. Refer to table 4.1
- 2. Variables of value types directly contain their data, and variables of reference type store references to their data.
- 3. Value can be any number between 0 to 4,294,967,295

### Key terms

- Value types
- Reference types
- Implicit conversion
- Explicit conversion

### References

- Unicode: https://docs.microsoft.com/en-us/dotnet/standard/base-types/character-encoding-introduction
- ShallowCopy: https://www.c-sharpcorner.com/UploadFile/56fb14/shallow-copy-and-deep-copy-of-instance-using-C-Sharp/
- Bitwise and Shift Operators: https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/operators/bitwise-and-shift-operators

## CHAPTER 5

### Enhancing Pattern Matching

### Introduction

When working with code, it is essential to know precisely what the particular language can do and what features it has. C# has always been capable of doing good pattern matching, but C# has taken pattern matching to the next level.

### Structure

The following topics are to be covered:

- Parenthesized patterns
- Conjunctive and patterns
- Disjunctive or patterns
- Negated not patterns
- Relational patterns

### Objective

The objective of this chapter is to introduce Pattern Matching in C#. We will have a look at various patterns, including parenthesized, relational, and “and, or, and not” patterns.

### Parenthesized patterns

Parentheses inside patterns enriches the syntax for patterns and make conditions clearer. Take a look at the following statement:

```
public static string Grade(float percentage) =>
percentage is >= 50 and <= 74 or >= 75 and <= 100;
```

This is a small test to test the value of the percentage. If the percentage is between 50 and 74 or between 75 and 100, then something must happen. But this reads difficult, so let us make use of parentheses to make it read better:

```
public static string Grade(float percentage) =>
percentage is (>= 50 and <= 74) or (>= 75 and <= 100);
```

Now, it is clear what gets tested for.

### Conjunctive and patterns

This pattern matches an expression when both patterns match the expression.
For example:

```
Console.WriteLine(Grades(10)); //Between 0 and 14
Console.WriteLine(Grades(41)); //Between 40 and 59
Console.WriteLine(Grades(72)); //Between 60 and 100
```

```
static string Grades(float percentage) => percentage switch
{
    < 0 => "0",
    >= 0 and < 15 => "Between 0 and 14",
    >= 15 and < 30 => "Between 15 and 29",
    >= 40 and < 60 => "Between 40 and 59",
    >= 60 and <= 100 => "Between 60 and 100",
    double.NaN => "Not a Number",
};
```

In this example, we check if a given number is in a range, for instance, greater than or equal to 15 AND less than 30.

### Disjunctive or patterns

This pattern matches an expression when either of patterns matches the expression, for example:

```
Console.WriteLine(GetFoodType("Tomato")); //Fruit
Console.WriteLine(GetFoodType("Beef")); //Meat
Console.WriteLine(GetFoodType("Cabbage")); //Vegetable
```

```
static string GetFoodType(string food) => food switch
{
    "Orange" or "Apple" or "Tomato" => "Fruit",
    "Pork" or "Beef" or "Mutton" => "Meat",
    "Cabbage" or "Carrot" or "Pumpkin" => "Vegetable",
    _ => throw new ArgumentOutOfRangeException(nameof(food),
    $"food must contain a value."),
};
```

If either Orange, Apple, or Tomato has been entered, then the output would be Fruit. If either Pork, Beef, or Mutton has been entered, then the output will be Meat and the same principle for Vegetable.

### Negated not patterns

This is a pattern that matches an expression when the negated pattern does not match the expression. Here is an example:

```
if (Subject is not null)
{
    //Does something only if Subject is not null
}
```

### Relational patterns

This pattern matches an expression result with a constant. For example:

```
Console.WriteLine(Grades(100)); //Greater than or equals to 100
Console.WriteLine(Grades(77)); // Less than or equals to 99
static string Grade(float percentage) => percentage switch
{
    >= 100 => "Greater than or equals to 100",
    <= 99 => "Less than or equals to 99",
    >= 60 and <= 100 => "Between 60 and 100",
    double.NaN => "Not a Number",
};
```

In this example, we check the value of a given number with the relational operators: <, >, <=, or >=.

### Practical

Let us apply all of these practically. We will start off by creating a Console application, then add each section's code inside of it. Follow these steps:

- 1. Open Visual Studio 2019.
- 2. Create a New Project, as shown in the following figure 5.1:

![](img/edfb5378285ba909749703ad118a8778_74_0.png)

Figure 5.1: Create a new Project

- 3. Name the new project Pattern_Ex.
- 4. Edit the Program.cs file to resemble the following code:

```
using System;

namespace Pattern_Ex
{
    class Program
    {
        static void Main(string[] args)
        {
            char c = 't';
            if ((c is >= 'a' and <= 'z') or (>= 'A' and <= 'Z')))
                Console.WriteLine("Alphabetical Letter");
        }
    }
}
```

There may be errors due to the fact that we are using .NET 5 or higher to be compatible with C#. To fix this, follow these steps:

- 1. Open the Properties page for the project by clicking Project | Project Name (in our case Pattern_Ex) | Properties.
- 2. Ensure that the Application tab is selected.
- 3. Click on the Target Framework dropdown. Notice that .NET Frameworks 5 and 6 are not shown in the list.
- 4. Click on Install other Frameworks:

![](img/edfb5378285ba909749703ad118a8778_75_0.png)

Figure 5.2: Install other frameworks

This will open up a browser page with the URL: https://dotnet.microsoft.com/download/visual-studio-sdks?utm_source=getdotnetsdk&utm_medium=referral allowing us to download the latest version of the .NET SDK (Software Development Kit):

| Version | Status | Visual Studio 2017 SDK | Visual Studio 2019 SDK | Runtime | Release notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| .NET 6.0 | Preview | N/A | N/A | .NET Runtime 6.0... | Release notes |
| .NET 5.0 | Current | N/A | .NET 5.0 SDK... | .NET Runtime 5.0... | Release notes |
| .NET Core 3.1 | LTS | N/A | .NET Core 3.1 SDK... | .NET Runtime 3.1... | Release notes |
| .NET Core 3.0 | End of Life | N/A | .NET Core 3.0 SDK... | .NET Runtime 3.0... | Release notes |
| .NET Core 2.2 | End of Life | .NET Core 2.2 SDK... | .NET Core 2.2 SDK... | .NET Runtime 2.2... | Release notes |

Figure 5.3: .NET SDK download page

- 5. Choose the version (for example: .NET 5 or .NET 6) to install and click on it to install it.
- 6. After the download has been completed, double-click on it to start the installation process:

![](img/edfb5378285ba909749703ad118a8778_76_0.png)

Figure 5.4: Install .NET SDK

- 7. Click Install. A screen similar to figure 5.5 will display:

![](img/edfb5378285ba909749703ad118a8778_77_0.png)

Figure 5.5: Install .NET runtime

- 8. After the installation, click Close.
- 9. Back on the Downloads page, download the Runtime as well.
- 10. Click Install.
- 11. If necessary, restart Visual Studio.

In Visual Studio 2019, ensure that the Options that enable preview versions of the .NET Core SDK are enabled by selecting: Tools | Options | Preview Features.

In Visual Studio 2019 preview, the previous step can be skipped as all the preview features are already installed.

### Conclusion

In this chapter, we concentrated on the most anticipated pattern-matching features of C#. They are quite powerful and versatile, as we saw. In the upcoming chapter, we will learn about the various types of Collections, boxing, unboxing, and thread safety.

### Points to remember

- Pattern matching is a technique where an expression is tested in order to determine if it has certain characteristics.
- Parentheses inside patterns enrich the syntax for patterns and make conditions clearer.
- Conjunctive and pattern match an expression when both patterns match the expression.
- .NET Framework 5 and higher is needed to be able to achieve these types of Pattern Matching.

### Questions

- 1. Explain the term: Disjunctive or patterns.
- 2. Define the term: Relational patterns.
- 3. Explain: Negated not patterns

### Answers

- 1. This pattern matches an expression when either of the patterns matches the expression.
- 2. This pattern matches an expression result with a constant.
- 3. This is a pattern that matches an expression when the negated pattern does not match the expression.

### Key terms

- Parenthesized patterns
- Conjunctive and patterns
- Disjunctive or patterns
- Negated not patterns
- Search paths

### References
