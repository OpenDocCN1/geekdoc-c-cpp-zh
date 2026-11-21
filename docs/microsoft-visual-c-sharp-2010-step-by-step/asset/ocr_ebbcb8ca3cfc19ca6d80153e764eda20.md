# Comparing Dates in Real-World Applications

Now that you have seen how to use a rather long and complicated series of `if` and `else` statements, I should mention that this is not the technique you would use to compare dates in a real-world application. In the Microsoft .NET Framework class library, dates are held using a special type called `DateTime`. If you look at the `dateCompare` method you have written in the preceding exercise, you will see that the two parameters, `leftHandSide` and `rightHandSide`, are `DateTime` values. The logic you have written compares only the date part of these variables—there is also a time element. For two `DateTime` values to be considered equal, they should not only have the same date but also the same time. Comparing dates and times is such a common operation that the `DateTime` type has a built-in method called `Compare` for doing just that. The `Compare` method takes two `DateTime` arguments and compares them, returning a value indicating whether the first argument is less than the second, in which case the result will be negative; whether the first argument is greater than the second, in which case the result will be positive; or whether both arguments represent the same date and time, in which case the result will be 0.

# Using switch Statements

Sometimes when you write a cascading `if` statement, all the `if` statements look similar because they all evaluate an identical expression. The only difference is that each `if` compares the result of the expression with a different value. For example, consider the following block of code that uses an `if` statement to examine the value in the `day` variable and work out which day of the week it is:

```
if (day == 0)
    dayName = "Sunday";
else if (day == 1)
    dayName = "Monday";
else if (day == 2)
    dayName = "Tuesday";
else if (day == 3)
    dayName = "Wednesday";
...
else
    dayName = "Unknown";
```

In these situations, often you can rewrite the cascading `if` statement as a `switch` statement to make your program more efficient and more readable.