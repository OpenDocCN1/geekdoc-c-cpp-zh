# Switch - Another Way to Branch

In addition to if/then/else type statements, the switch structure can be used when there are multiple selection possibilities. switch is used to make decisions based on the value of a single variable. The structure is: switch (variable)

```
{
    case [variable has this value]: [process this code]
        break;
    case [variable has this value]: [process this code]
        break;
    case [variable has this value]: [process this code]
        break;
    default:
        [process this code]
        break;
}
```

The way this works is that the value of variable is examined. Each case statement is then sequentially examined until the value matches one of the specified cases. Once found, the corresponding code is executed. If no case match is found, the code in the default segment (if there) is executed. The break statements transfer program execution to the line following the closing right brace. These statements are optional, but will almost always be there. If a break is not executed, all code following the case processed will also be processed (until a break is seen or the end of the structure is reached). This is different behavior than if statements where only one 'case' could be executed.

As an example, say we've written this code using the if statement: if (age == 5)

```
{
    category = "Kindergarten";
}
else if (age == 6)
{
    category = "First Grade";
}
else if (age == 7)
{
    category = "Second Grade";
}
else if (age == 8)
{
    category = "Third Grade";
}
```