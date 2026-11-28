This approach has similar problems. While the text "Fall" is far less likely to be misinterpreted, "Fall", "fall", "Faaall", and "Autumn" are not the same string. And nothing prevents us from doing something like current = "Monday". C# provides a better solution to this problem: defining a new type called an enumeration.

# ENUMERATION BASICS

An enumeration or an enumerated type is a type whose choices are one of a small list of possible options. The verb enumerate means "to list off things, one by one," hence the name. We can define new enumerations in our code to represent concepts of this nature.

Enumerations only work when you have a relatively small set (a few, tens, or maybe hundreds) of choices, especially when you can make an exhaustive list, not leaving anything out. For example, the Boolean values true and false would be an excellent enumeration if they were not already part of the bool type. With only four choices, the year's seasons are also a great candidate for an enumeration.

# Defining an Enumeration

Before we can use an enumeration, we have to define it. New type definitions, including enumerations, must come after our main method and the methods it owns (or in a separate file, as we will do later). However, when we create multiple new types, their relative order does not matter.

```
Console.WriteLine("Hello, World!");
```

```
// <-- Add new enumerations here, at the end of your file.
```

The following defines a new enumeration to represent seasons:

```
enum Season { Winter, Spring, Summer, Fall }
```

To define a new enumeration, you start with the enum keyword, followed by the enumeration's name (Season). A set of curly braces contains the options for the enumeration, separated by commas. In C#, it is common to use UpperCamelCase for type names (including enumeration names) and enumeration members. The above code used Season instead of season or SEASON, and Winter instead of WINTER or winter for that reason. Of course, the choice is yours, but I recommend giving this standard convention a try.

Once placed in the rest of the code, the entire file might look like this:

```
Console.WriteLine("Hello, World!");
```

```
enum Season { Winter, Spring, Summer, Fall } // New types MUST go after other // code (or in another file).
```

Unlike methods, type definitions like this do not live inside your main method. The code map looks like this instead: