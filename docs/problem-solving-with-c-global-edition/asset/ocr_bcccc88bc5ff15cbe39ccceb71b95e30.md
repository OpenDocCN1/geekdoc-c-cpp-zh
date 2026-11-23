# DISPLAY 2.8 An if-else Statement (part 2 of 2)

# Sample Dialogue 2

```
Enter the hourly rate of pay: $10.00
Enter the number of hours worked,
rounded to a whole number of hours: 41
Hours = 41
Hourly pay rate = $10.00
Gross pay = $415.00
```

# DISPLAY 2.9 Syntax for an if-else Statement

# A Single Statement for Each Alternative:

```
1 if (Boolean_Expression)
2     Yes_Statement
3 else
4     No_Statement
```

# A Sequence of Statements for Each Alternative:

```
5 if (Boolean_Expression)
6 {
7     Yes_Statement_1
8     Yes_Statement_2
9     ...
10    Yes_Statement_Last
11 }
12 else
13 {
14    No_Statement_1
15    No_Statement_2
16    ...
17    No_Statement_Last
18 }
```

A Boolean expression is any expression that is either true or false. An if-else statement always contains a Boolean_Expression. The simplest form for a Boolean_Expression consists of two expressions, such as numbers or variables, that are compared with one of the comparison operators shown in Display 2.10. Notice that some of the operators are spelled with two symbols: for example, ==, !=, <>, >=. Be sure to notice that you use a double equal ==