# MAKING DECISIONS USING THE switch STATEMENT

By nesting a series of if and else statements, you can choose from any number of alternatives. For example, suppose you want to print different strings based on a student's class year. Figure 3-18 shows the logic using nested if statements. The program segment tests the year variable four times and executes one of four statements, or displays an error message.

```
if (year == 1)
    Console.WriteLine("Freshman");
else
    if (year == 2)
        Console.WriteLine("Sophomore");
    else
        if (year == 3)
            Console.WriteLine("Junior");
        else
            if (year == 4)
                Console.WriteLine("Senior");
            else
                Console.WriteLine("Invalid year");
```

Figure 3-18 Executing multiple alternatives using a series of if statements

An alternative to the series of nested if statements in Figure 3-18 is to use the switch structure (see Figure 3-19). The switch structure tests a single variable against a series of exact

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
        Console.WriteLine("Junior");
        break;
    case 4:
        Console.WriteLine("Senior");
        break;
    default:
        Console.WriteLine("Invalid year");
        break;
}
```

Figure 3-19 Executing multiple alternatives using a switch statement