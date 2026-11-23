The first thing that happens when a while loop is executed is that the controlling Boolean expression is evaluated. If the Boolean expression evaluates to false at that point, then the body of the loop is never executed. It may seem pointless to execute the body of a loop zero times, but that is sometimes the desired action. For example, a while loop is often used to sum a list of numbers, but the list could be empty. To be more specific, a checkbook balancing program might use a while loop to sum the values of all the checks you have written in a month—but you might take a month's vacation and write no checks at all. In that case, there are zero numbers to sum and so the loop is iterated zero times.

# Increment and Decrement Operators Revisited

You have used the increment operator as a statement that increments the value of a variable by 1. For example, the following will output 42 to the screen:

```
int number = 41;
number++;
cout << number;
```

Thus far we have always used the increment operator as a statement. But the increment operator is also an operator, just like the + and ? operators. An expression like number++ also returns a value, so number++ can be used in an arithmetic expression such as

```
2 * (number++)
```

The expression number++ first returns the value of the variable number, and then the value of number is increased by 1. For example, consider the following code:

```
int number = 2;
int value_produced = 2 * (number++);
cout << value_produced << endl;
cout << number << endl;
```

This code will produce the following output:

+   4
+   3

Notice the expression 2 * (number++). When C++ evaluates this expression, it uses the value that number has before it is incremented, not the value that it has after it is incremented. Thus, the value produced by the expression number++ is 2, even though the increment operator changes the value of number to 3. This may seem strange, but sometimes it is just what you want. And, as you are about to see, if you want an expression that behaves differently, you can have it.

The expression v++ evaluates to the value of the variable v, and then the value of the variable v is incremented by 1. If you reverse the order and place