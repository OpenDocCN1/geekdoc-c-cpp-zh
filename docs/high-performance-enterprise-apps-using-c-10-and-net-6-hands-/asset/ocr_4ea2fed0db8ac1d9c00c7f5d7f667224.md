# Objective

The objective of this chapter is to make sure your C# skills are up to date by going through the C# language's origins, then tuning up on the inner workings of the C# language.

# The origins of C#

C# has come a long way since being shipped with the first version of the .NET Framework in the year 2000. Originally named Cool (C-like Object-Oriented Language), C# has morphed into one of the most popular and powerful programming languages in the world.

We need to understand what makes the language tick before we can use it productively. Let us explore the common language concepts.

# Variables and constants

A variable in programming terms is a named memory location in which you can store information. This information can be words (strings), whole numbers (integers), decimal numbers (floats), dates, yes/no values (Boolean), and so on. We will go into detail on data types a bit later.

A variable gets its value through a process called an assignment, and it looks like the next statement:

```
VariableName1 = Value;
```

Better examples follow:

```
VariableName2 = 2;
```

```
VariableName3 = "Hello!";
```

**VariableName2** now contains a value of 2, and **VariableName3** contains the string `Hello!` The values stored inside variables can be changed at any time. For example, the value inside the **VariableName2** variable can be changed to 50, 100, or even 10,000.

A constant's value cannot change after it has been assigned a value. Perfect examples of constants are as follows:

| Constant | Value |
|---|---|
| The number of months in a year | 12 |