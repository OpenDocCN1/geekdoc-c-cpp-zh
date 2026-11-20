# Logical AND

You would use the AND operator, &&, where you have two conditions that must both be true for a true result. You want to be rich and healthy. Thus the && operator produces the result true when both operands have the value true, and false otherwise.

You could use the && operator when you are testing a character to determine whether it's an uppercase letter; the value being tested must be both greater than or equal to 'A' and less than or equal to 'Z'. Both conditions must return true for the value to be a capital letter.

> NOTE As before, the conditions you combine using logical operators may return numerical values. Remember that a non-zero value converts to the value true; zero converts to false.

Taking the example of a value stored in a char variable letter, you could replace the test that uses two ifs with one that uses only a single if and the && operator:

```
if((letter >= 'A') && (letter <= 'Z'))
    cout << "This is a capital letter.";
```

The parentheses inside the expression that is the if condition ensure that there is no doubt that the comparison operations are executed first, which makes the statement clearer. Here, the output statement is executed only if both of the conditions that are combined by the && operator are true.

> NOTE If the left operand for the && operator is false, the right operand will not be evaluated. This becomes significant if the right operand is an expression that can change something, such as an expression involving the ++ or -- operator. For example, in the expression x>=5 && ++n<10, n will not be incremented if x is less than 5.

# Logical OR

The OR operator, ||, applies when you have two conditions where you want a true result if either or both of them are true. For example, you might be considered credit worthy for a loan from the bank if your income was at least $100,000 a year, or if you had $1,000,000 in cash. This could be tested using the following if:

```
if((income >= 100000.00) || (capital >= 1000000))
    cout << "How much would you like to borrow, Sir", grovel, grovel?";
```

The ingratiating response emerges when either or both of the conditions are true. (A better response might be, “Why do you want to borrow?” It’s strange how banks lend you money only if you don’t need it.)

You only get a false result with the || operator when both operands are false.