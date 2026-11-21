
## Using an enumeration

After you've declared an enumeration, you can use it in the same way you do any other type. If the name of your enumeration is Season, you can create variables of type Season, fields of type Season, and parameters of type Season, as shown in this example:

```
enum Season { Spring, Summer, Fall, Winter }
class Example
{
    public void Method(Season parameter) // method parameter example
    {
        Season localVariable; // local variable example
        ...
    }
    private Season currentSeason; // field example
}
```

Before you can read the value of an enumeration variable, it must be assigned a value. You can assign a value that is defined by the enumeration only to an enumeration variable, as illustrated here:

```
Season colorful = Season.Fall;
Console.WriteLine(colorful); // writes out 'Fall'
```

> Note As with all value types, you can create a nullable version of an enumeration variable by using the ? modifier. You can then assign the null value, as well as the values defined by the enumeration, to the variable:
> Season? colorful = null;

Notice that you must write Season.Fall rather than just Fall. All enumeration literal names are scoped by their enumeration type, which makes it possible for different enumerations to contain literals with the same name.

Also, notice that when you display an enumeration variable by using Console.WriteLine, the compiler generates code that writes out the name of the literal whose value matches the value of the variable. If needed, you can explicitly convert an enumeration variable to a string that represents its current value by using the built-in ToString method that all enumerations automatically contain, as demonstrated in the following example:

```
string name = colorful.ToString();
Console.WriteLine(name); // also writes out 'Fall'
```

You can employ many of the standard operators used for integer variables on enumeration variables (except the bitwise and shift operators, which are covered in Chapter 16, "Handling binary data and using indexes"). For example, you can compare two enumeration variables of the same type for equality by using the equality operator (==), and you can even perform arithmetic on an enumeration variable—although the result might not always be meaningful!

## Choosing enumeration literal values

Internally, an enumeration type associates an integer value with each element of the enumeration. By default, the numbering starts at 0 for the first element and goes up in steps of 1.

It’s possible to retrieve the underlying integer value of an enumeration variable. To do this, you must cast it to its underlying type. The discussion in Chapter 8 on unboxing explains that casting a type converts the data from one type to another as long as the conversion is valid and meaningful.

The following code example writes out the value 2 and not the word Fall (remember, in the Season enumeration, Spring is 0, Summer 1, Fall 2, and Winter 3):

```
enum Season { Spring, Summer, Fall, Winter }
...
Season colorful = Season.Fall;
Console.WriteLine((int)colorful); // writes out '2'
```

If you prefer, you can associate a specific integer constant (such as 1) with an enumeration literal (such as Spring), as in the following example:

```
enum Season { Spring = 1, Summer, Fall, Winter }
```

> **Important** The integer value with which you initialize an enumeration literal must be a compile-time constant value (such as 1).

If you don’t explicitly give an enumeration literal a constant integer value, the compiler gives it a value that is one greater than the value of the previous enumeration literal, except for the very first enumeration literal, to which the compiler gives the default value 0. In the preceding example, the underlying values of Spring, Summer, Fall, and Winter are now 1, 2, 3, and 4.

You’re allowed to give more than one enumeration literal the same underlying value. For example, in the United Kingdom, fall is referred to as autumn. You can cater to both cultures as follows:

```
enum Season { Spring, Summer, Fall, Autumn = Fall, Winter }
```

## Choosing an enumeration’s underlying type

When you declare an enumeration, the enumeration literals are given values of type int. You can also choose to base your enumeration on a different underlying integer type. For example, to declare that the underlying type for Season is a short rather than an int, you can write this:

```
enum Season : short { Spring, Summer, Fall, Winter }
```

The main reason for using short is to save memory; an int occupies more memory than a short, and if you don’t need the entire range of values available to an int, using a smaller data type can make sense.

You can base an enumeration on any of the eight integer types: byte, sbyte, short, ushort, int, uint, long, or ulong. The values of all the enumeration literals must fit within the range of the chosen base type. For example, if you base an enumeration on the byte data type, you can have a maximum of 256 literals (starting at 0).

Now that you know how to declare an enumeration, the next step is to use it. In the following exercise, you'll work with a console application to declare and use an enumeration that represents the months of the year.

## To create and use an enumeration

- 1. Start Microsoft Visual Studio 2022 if it is not already running.
- 2. Open the **StructsAndEnums** solution, which is located in the **\\Microsoft Press\\VCBS\\Chapter 9\\StructsAndEnums** folder in your **Documents** folder.
- 3. In the Code and Text Editor window, display the Month.cs file. The source file is empty apart from the declaration of a namespace called StructsAndEnums and a // TODO: comment.
- 4. Replace the // TODO: comment with the enumeration named Month within the StructsAndEnums namespace, as shown in bold in the code that follows. This enumeration models the months of the year. The 12 enumeration literals for Month are January through December.

```
namespace StructsAndEnums
{
    enum Month
    {
        January, February, March, April,
        May, June, July, August,
        September, October, November, December
    }
}
```

- 5. Display the Program.cs file in the Code and Text Editor window. As in the exercises in previous chapters, the Main method calls the dowork method and traps any exceptions that occur.
- 6. In the Code and Text Editor window, add a statement to the dowork method to declare a variable named first of type Month and initialize it to Month.January. Add another statement to write the value of the first variable to the console. The dowork method should look like this:

```
static void dowork()
{
    Month first = Month.January;
    Console.WriteLine(first);
}
```

Note When you type the period following Month, Microsoft IntelliSense automatically displays all the values in the Month enumeration.

- 7. On the **Debug** menu, select **Start Without Debugging**.

Visual Studio 2022 builds and runs the program. Confirm that the word January is written to the console.

- 8. Press **Enter** to close the program and return to the Visual Studio 2022 programming environment.
- 9. Add two more statements to the dowork method to increment the first variable and display its new value to the console, as shown in bold here:

```csharp
static void dowork()
{
    Month first = Month.January;
    Console.WriteLine(first);
    first++;
    Console.WriteLine(first);
}
```

- 10. On the **Debug** menu, select **Start Without Debugging**.

Visual Studio 2022 builds and runs the program. Confirm that the words January and February are written to the console.

Notice that performing a mathematical operation (such as the increment operation) on an enumeration variable changes the internal integer value of the variable. When the variable is written to the console, the corresponding enumeration value is displayed.

- 11. Press **Enter** to close the program and return to the Visual Studio 2022 programming environment.
- 12. Modify the first statement in the dowork method to initialize the first variable to Month.December, as shown in bold here:

```csharp
static void dowork()
{
    Month first = Month.December;
    Console.WriteLine(first);
    first--;
    Console.WriteLine(first);
}
```

- 13. On the **Debug** menu, select **Start Without Debugging**.

Visual Studio 2022 builds and runs the program. This time, the word December is written to the console, followed by the number 12.
