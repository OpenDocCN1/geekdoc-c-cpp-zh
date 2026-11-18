# 14. Conditional statements – switch

The switch statement is a shorthand form of the if statement where the possible values for a variable can be listed and different statements are executed for each value.

The variable must be of an ordinal type – integer or character.

```
char direction;
switch (direction) {
case 'n': System.out.println ("North");
    break;
case 's': System.out.println ("South");
    break;
case 'e': System.out.println ("East");
    break;
case 'w': System.out.println ("West");
    break;
}
```

The default case handles unexpected values.

```
switch (direction) {
case 'n': System.out.println ("North");
    break;
case 's': System.out.println ("South");
    break;
case 'e': System.out.println ("East");
    break;
case 'w': System.out.println ("West");
    break;
default: System.out.println ("Invalid direction!");
}
```

More than one value can be associated with a case.

```
switch (direction) {
case 'n':
case 'N': System.out.println ("North");
    break;
case 's':
case 'S': System.out.println ("South");
    break;
case 'e':
case 'E': System.out.println ("East");
    break;
case 'w':
case 'W': System.out.println ("West");
    break;
default: System.out.println ("Invalid direction!");
}
```

# 15. Loops – for loops

A for loop is determinate. It executes a number of times that can be determined before the first execution.

The loop is controlled by an initial statement, a continuation condition, and a statement that is executed each time the loop runs.