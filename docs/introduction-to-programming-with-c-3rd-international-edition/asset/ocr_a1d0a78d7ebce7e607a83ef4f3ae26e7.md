| Variables | Line# | 8 | 11 | 14 | 17 | 20 | 23 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| totalSeconds | | 1203183086 | | | | | |
| currentSecond | | | 26 | | | | |
| totalMinutes | | | | 20053051 | | | |
| currentMinute | | | | | 31 | | |
| totalHours | | | | | | 334217 | |
| currentHour | | | | | | | 17 |

When time(0) (line 8) is invoked, it returns the difference, measured in seconds, between the current GMT and midnight, January 1, 1970 GMT.

# 2.20 How do you obtain the current second, minute, and hour?

# 2.11 Augmented Assignment Operators

The operators +, -, *, /, and % can be combined with the assignment operator to form augmented operators.

Often, the current value of a variable is used, modified, and then reassigned back to the same variable. For example, the following statement increases the variable count by 1:

```
count = count + 1;
```

C++ allows you to combine assignment and addition operators using an augmented assignment operator. For example, the preceding statement can be written as follows:

```
count += 8;
```

The += is called the addition assignment operator. Other augmented operators are shown in Table 2.3.

| Operator | Name | Example | Equivalent |
| :--- | :--- | :--- | :--- |
| += | Addition assignment | i += 8 | i = i + 8 |
| -= | Subtraction assignment | i -= 8 | i = i - 8 |
| *= | Multiplication assignment | i *= 8 | i = i * 8 |
| /= | Division assignment | i /= 8 | i = i / 8 |
| %= | Modulus assignment | i %= 8 | i = i % 8 |

The augmented assignment is performed last after the other operators in the expression are evaluated. For example,

```
x /= 4 + 5.5 * 1.5;
```

is same as

```
x = x / (4 + 5.5 * 1.5);
```