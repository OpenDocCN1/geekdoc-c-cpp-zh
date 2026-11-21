Not allowing code to reach the end of a case is known as the “no fall through rule” because in other programming languages, such as Java and C++, this syntax would be allowed; when year equals 1, both “Freshman” and “Sophomore” would be displayed. Falling through to the next case is not allowed in C#; the most common way to avoid this error is to use a break statement at the end of each case.

> NOTE The governing type of a switch statement is established by the switch expression. The governing type can be sbyte, byte, short, ushort, int, uint, long, ulong, char, string, or an enum type. An enum is an enumeration—a programmer-defined type that declares a set of constants. You will use enumerations in Chapter 11.

A switch does not need to contain a default case. If the test expression in a switch does not match any of the case label values, and there is no default value, then the program simply continues with the next executable statement. However, it is good programming practice to include a default label in a switch structure; that way, you provide for actions when your data does not match any case. The default label does not have to appear last, although usually it does.

You can use multiple labels to govern a list of statements. For example, in the code in Figure 3-20, “Upperclass” is displayed whether the year value is 3 or 4.

> TIP You receive a compiler error if two or more case label values in a switch statement are the same.

```
switch (year)
{
    case 1:
        Console.WriteLine("Freshman");
        break;
    case 2:
        Console.WriteLine("Sophomore");
        break;
    case 3:
    case 4:
        Console.WriteLine("Upperclass");
        break;
    default:
        Console.WriteLine("Invalid year");
        break;
}
```

Figure 3-20 Example switch structure using multiple labels to execute a single statement block

You are never required to use a switch structure; you can always achieve the same results with nested if statements. The switch structure is simply a convenience you can use when there are several alternative courses of action depending on a match with a variable. Additionally, it makes sense to use a switch only when there are a reasonable number of specific matching values to be tested. For example, if every sale amount from $1 to $500