Some programmers always use braces with conditionals and other blocks of code, even when unnecessary:

```
if (zombies == 0)
{
    std::cout << "No more zombies!\n";
}
else
{
    std::cout << "Beware the zombie apocalypse!\n";
}
```

This is permitted by the compiler and makes the if and else blocks of code more visually distinct. It also avoids bugs that occur when a single statement is turned into a compound statement by adding a new line, but the programmer forgets to enclose it within braces.

> Remember that whitespace and indentation are meaningful to you as a programmer but entirely meaningless to the compiler. It doesn’t care how if statements line up.

# Logical Operators

The if-else conditionals used so far have a single expression as the condition. It’s possible to test more than one condition using the logical operators && (also called AND) and || (OR). The logical operator ! (NOT) tests whether an expression is false.

These operators are listed in Table 4.3.

| Operator | Symbol | Example |
| :--- | :--- | :--- |
| AND | && | grade >= 70 && grade < 80 |
| OR | || | grade > 100 || grade < 1 |
| NOT | ! | !grade >= 70 |

# AND Operator

The logical AND operator evaluates two expressions. If both expressions are true, the logical AND expression is true, as well. Consider this statement:

```
if ((x == 5) && (y == 5))
```