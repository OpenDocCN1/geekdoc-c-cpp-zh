# The basic syntax for coding a method

```
```
{public|private} returnType MethodName([parameterList])
{
 statements
}
```
```

# A method with no parameters and no return type

```
```
private void DisableButtons()
{
 btnCalculate.Enabled = false;
 btnExit.Enabled = false;
}
```
```

# A method with one parameter that returns a decimal value

```
```
private decimal GetDiscountPercent(decimal subtotal)
{
 decimal discountPercent = 0m;
 if (subtotal >= 500)
  discountPercent = .2m;
 else
  discountPercent = .1m;
 return discountPercent;
}
```
```

# A method with three parameters that returns a decimal value

```
```
private decimal CalculateFutureValue(decimal monthlyInvestment,
 decimal monthlyInterestRate, int months)
{
 decimal futureValue = 0m;
 for (int i = 0; i < months; i++)
 {
  futureValue = (futureValue + monthlyInvestment)
   * (1 + monthlyInterestRate);
 }
 return futureValue;
}
```
```

# Description

+   - To allow other classes to access a method, use the public access modifier. To prevent other classes from accessing a method, use the private modifier.
+   - To code a method that doesn’t return data, use the void keyword for the return type. To code a method that returns data, code a return type in the method declaration and code a return statement in the body of the method. The return statement ends the execution of the current method and returns the specified value to the calling method.
+   - Within the parentheses of a method, you can code an optional parameter list that contains one or more parameters, with the parameters separated by commas. When you code a parameter, you must code a data type and you must provide a name for the parameter.
+   - The name of a method plus its parameter list form the signature of the method, which must be unique.