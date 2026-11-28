# # Combined Assignment Operators

![](bbox=[0.068, 0.112, 0.126, 0.215])

Quite often programs have assignment statements of the following form:

```
number = number + 1;
```

The expression on the right side of the assignment operator gives the value of number plus 1. The result is then assigned to number, replacing the value previously stored there. Effectively, this statement adds 1 to number. In a similar fashion, the following statement subtracts 5 from number.

```
number = number - 5;
```

If you have never seen this type of statement before, it might cause some initial confusion because the same variable name appears on both sides of the assignment operator. Table 3-8 shows other examples of statements written this way.

| Statement | What It Does | Value of x After the Statement |
| :--- | :--- | :--- |
| x = x + 4; | Adds 4 to x | 10 |
| x = x - 3; | Subtracts 3 from x | 3 |
| x = x * 10; | Multiplies x by 10 | 60 |
| x = x / 2; | Divides x by 2 | 3 |
| x = x % 4 | Makes x the remainder of x / 4 | 2 |

Because these types of operations are so common in programming, C++ offers a special set of operators designed specifically for these jobs. Table 3-9 shows the combined assignment operators, also known as compound operators or arithmetic assignment operators.

| Operator | Example Usage | Equivalent To |
| :--- | :--- | :--- |
| += | x += 5; | x = x + 5; |
| -= | y -= 2; | y = y - 2; |
| *= | z *= 10; | z = z * 10; |
| /= | a /= b; | a = a / b; |
| %= | c %= 3; | c = c % 3; |

As you can see, the combined assignment operators do not require the programmer to type the variable name twice. Also, they give a clear indication of what is happening in the statement.