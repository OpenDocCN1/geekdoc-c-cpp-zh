Leap years, which have 366 days rather than 365, follow three rules:

+   - If the year is divisible by 4, it is a leap year,
+   - Unless the year is also divisible by 100, in which case it is not a leap year,
+   - Unless the year is divisible by 400, and it’s a leap year after all.

The isLeapYear( ) function in lines 21-45 uses several if and else statements to carry out these rules. The function returns the bool value true if a year is a leap year and false otherwise. The function takes an integer argument, the year to check.

There are four different return statements in the function, each of which ends the execution of the function in a different circumstance. Unlike other functions, the last line is not a return statement.

# Default Function Parameters

When a function is declared in a prototype to receive one or more parameters, the function only can be called with arguments of the proper data types. Consider a function that takes one integer:

```
bool isLeapYear(int year);
```

The isLeapYear( ) function must take an integer as the parameter, a requirement the compiler will check. Calling a function with a missing or invalid value causes a compiler error.

There’s one exception to this rule: If the function prototype declares a default value for a parameter, the function can be called without that parameter. The default value is used whenever the parameter is omitted. Here’s a revised prototype of isLeapYear( ) that includes a default year:

```
bool isLeapYear(int year = 2011);
```

If the isLeapYear( ) function is called without specifying a year, the default of 2011 is used.

A function’s definition does not change when default parameter are declared in the prototype.

When a function has more than one parameter, default values are assigned based on the order of the parameters. Any parameter can be assigned a default value, with one important restriction: If a parameter does not have a default value, no previous parameter may have a default value.