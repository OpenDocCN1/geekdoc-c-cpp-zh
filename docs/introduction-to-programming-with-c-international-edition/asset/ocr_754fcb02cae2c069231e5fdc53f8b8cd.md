# TABLE 2.4 Increment and Decrement Operators

| Operator | Name | Description | Example (assume i = 1) |
|---|---|---|---|
| ++var | preincrement | Increment var by 1 and use the new var value in the statement | `int j = ++i;`<br>`// j is 2, i is 2` |
| var++ | postincrement | Increment var by 1, but use the original var value in the statement | `int j = i++;`<br>`// j is 1, i is 2` |
| --var | predecrement | Decrement var by 1 and use the new var value in the statement | `int j = --i;`<br>`// j is 0, i is 0` |
| var-- | postdecrement | Decrement var by 1 and use the original var value in the statement | `int j = i--;`<br>`// j is 1, i is 0` |

Here are additional examples to illustrate the differences between the prefix form of ++ (or --) and the postfix form of ++ (or --). Consider the following code:

```
```cpp
int i = 10;
int newNum = 10 * i++;      // Same effect as
cout << "i is " << i
    << ", newNum is " << newNum;
```
```

```
```cpp
int newNum = 10 * i;
i = i + 1;
```
```

i is 11, newNum is 100

In this case, i is incremented by 1, then the old value of i is used in the multiplication. So newNum becomes 100. If i++ is replaced by ++i as follows,

```
```cpp
int i = 10;
int newNum = 10 * (++i);      // Same effect as
cout << "i is " << i
    << ", newNum is " << newNum;
```
```

```
```cpp
i = i + 1;
int newNum = 10 * i;
```
```

i is 11, newNum is 110

i is incremented by 1, and the new value of i is used in the multiplication. Thus newNum becomes 110.

Here is another example:

```
```cpp
double x = 1.1;
double y = 5.4;
double z = x-- + (++y);
```
```

After all three lines are executed, x becomes 0.1, y becomes 6.4, and z becomes 7.5.

**Caution**
For binary operators, C++ does not specify the operand evaluation order. Normally, you may assume that the left operand is evaluated before the right operand. This is not guaranteed in C++. For example, suppose i is 1, then the expression

++i + i