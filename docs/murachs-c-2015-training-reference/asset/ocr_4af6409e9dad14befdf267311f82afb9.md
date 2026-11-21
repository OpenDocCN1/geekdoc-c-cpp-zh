# The syntax for an optional parameter

```
type parameterName = defaultvalue
```

# The GetFutureValue method with two optional parameters

```
private decimal GetFutureValue(decimal monthlyInvestment,
    decimal monthlyInterestRate = 0.05m, int months = 12)
{
    decimal futureValue = 0m;
    for (int i = 0; i < months; i++)
    {
        futureValue = (futureValue + monthlyInvestment) *
            (1 + monthlyInterestRate);
    }
    return futureValue;
}
```

# A statement that passes arguments for all three parameters to the function

```
decimal futureValue =
this.GetFutureValue(monthlyInvestment, monthlyInterestRate, months)
```

# A statement that omits the argument for the third parameter

```
decimal futureValue =
this.GetFutureValue(monthlyInvestment, monthlyInterestRate)
```

# Two statements that pass the arguments for two parameters by name

```
decimal futureValue =
this.GetFutureValue(monthlyInvestment:monthlyInvestment, months:months)
decimal futureValue =
this.GetFutureValue(months:months, monthlyInvestment:monthlyInvestment)
```

# A statement that passes one argument by position and one by name

```
decimal futureValue =
this.GetFutureValue(monthlyInvestment, months:months)
```

# Description

+   - The parameter list for a method can include one or more *optional parameters*. Then, you don't have to supply a value for those parameters when you call the method.
+   - An optional parameter must be assigned a constant value as its default. Then, if a value isn't supplied for that parameter, the default value is used.
+   - If you define a parameter as optional, every parameter after that parameter in the parameter list must be defined as optional.
+   - If you pass a value to an optional parameter by position, you must pass a value to every other parameter before that parameter.
+   - When you use optional parameters, you may also want to *pass arguments by name*. To do that, you code the parameter name followed by a colon followed by the argument name.
+   - When you pass arguments by name, you can code the arguments in any sequence, and you can omit any of the optional parameters.
+   - You can also combine the two techniques for passing arguments and pass some by position and others by name.