# The syntax for calling a method

```
[this.]MethodName([argumentList])
```

# A statement that calls a method that has no parameters

```
this.DisableButtons();
```

# A statement that passes one argument

```
decimal discountPercent = this.GetDiscountPercent(subtotal);
```

# A statement that passes three arguments

```
decimal futureValue = CalculateFutureValue( monthlyInvestment, monthlyInterestRate, months);
```

# The IntelliSense feature for calling a method

![](bbox=[0.126, 0.325, 0.74, 0.55])

# Description

+   • When you call a method, you code an argument list with the arguments that are passed to the method. You can pass arguments by position or by name. See figure 6-3 for more information on passing arguments by name.

+   • When you pass arguments by position, the arguments must be in the same order as the parameters in the parameter list defined by the method.

+   • The arguments you pass to a method must have data types that are compatible with their corresponding parameters. However, the names of the arguments don't need to match the names of the parameters.

+   • When you call a method, the arguments that you code in the argument list that's passed to the method must be in the same order as the parameters in the parameter list defined by the method, and they must have compatible data types. However, the names of the arguments don't need to match the names of the parameters.

+   • When you call a method, Visual Studio's IntelliSense feature helps you enter the name of the method and the arguments of the method.