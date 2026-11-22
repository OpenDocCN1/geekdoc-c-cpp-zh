# 3. In the main function, delete the commented bold, italic, underlined code, and add the code in bold:

```
```
//vacationBudget;
vacationBudget.exchangeRate = 1.2500;
vacationBudget.budget = 100.00;
double numberDollars = 100;
double numberEuros = 100;
//vacationBudget.budget -= 100;
spendDollars(numberDollars);
//NSLog(@"Converting $%.2f dollars into euros leaves $.2f", vacationBudget.budget);
NSLog(@"Converting %.2f US dollars into euros leaves $.2f", numberDollars, vacationBudget.budget);
//vacationBudget.euroTransaction = 100*vacationBudget.exchangeRate;
//vacationBudget.budget -= vacationBudget.euroTransaction;
chargeEuros(numberEuros, vacationBudget.euroTransaction);
//NSLog(@"Charging 100 euros leaves $.2f", vacationBudget.budget);
NSLog(@"Charging %.2f euros leaves $.2f", numberEuros, vacationBudget.budget);
```
```

As you can see, you deleted the line of code

```
```
budget vacationBudget;
```
```

because you declared it in Step 2.

You declared two new variables:

```
```
double numberDollars = 100;
double numberEuros = 100;
```
```

These represent individual transactions (and you will have more, of course), and I use these variables as the function arguments.

You replaced the code

```
```
vacationBudget.budget -= 100;
```
```

with

```
```
spendDollars(numberDollars);
```
```

which calls the function spendDollars, passing it the number of dollars (numberDollars) just spent, as an argument.

And, similarly, you replaced the code

```
```
vacationBudget.euroTransaction =
    100 *vacationBudget.exchangeRate;
vacationBudget.budget -=
    vacationBudget.euroTransaction;
```
```