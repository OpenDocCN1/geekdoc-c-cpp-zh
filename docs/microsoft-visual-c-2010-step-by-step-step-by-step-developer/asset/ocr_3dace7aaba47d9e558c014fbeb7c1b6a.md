Microsoft Visual C# provides for a data type called bool. A bool variable can hold one of two values: true or false. For example, the following three statements declare a bool variable called areYouReady, assign true to that variable, and then write its value to the console:

```
bool areYouReady;
areYouReady = true;
Console.WriteLine(areYouReady); // writes True to the console
```

# Using Boolean Operators

A Boolean operator is an operator that performs a calculation whose result is either true or false. C# has several very useful Boolean operators, the simplest of which is the NOT operator, which is represented by the exclamation point, !. The ! operator negates a Boolean value, yielding the opposite of that value. In the preceding example, if the value of the variable areYouReady is true, the value of the expression !areYouReady is false.

# Understanding Equality and Relational Operators

Two Boolean operators that you will frequently use are the equality == and inequality != operators. You use these binary operators to find out whether one value is the same as another value of the same type. The following table summarizes how these operators work, using an int variable called age as an example.

| Operator | Meaning | Example | Outcome if age is 42 |
| :--- | :--- | :--- | :--- |
| == | Equal to | age == 100 | false |
| != | Not equal to | age != 0 | true |

Closely related to these two operators are the relational operators. You use these operators to find out whether a value is less than or greater than another value of the same type. The following table shows how to use these operators.

| Operator | Meaning | Example | Outcome if age is 42 |
| :--- | :--- | :--- | :--- |
| < | Less than | age < 21 | false |
| <= | Less than or equal to | age <= 18 | false |
| > | Greater than | age > 16 | true |
| >= | Greater than or equal to | age >= 30 | true |

Don't confuse the equality operator == with the assignment operator =. The expression x==y compares x with y and has the value true if the values are the same. The expression x=y assigns the value of y to x and returns the value of y as its result.