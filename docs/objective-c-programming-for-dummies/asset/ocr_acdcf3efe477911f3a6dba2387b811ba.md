This is actually a feature, because you can do something like the following:

```
typedef enum {cash, charge, atm} transactionType;
switch ([aTransaction returnType]) {
case atm:
case cash:
[europeBudget spendDollars:
[aTransaction returnAmount]];
break;
case charge:
[europeBudget chargeForeignCurrency:
[aTransaction returnAmount] doubleValue]];
break;
default:
break;
}
```

In this case, I decide I want a new transactionType of atm, but (for the time being at least) I want to treat it in the same way as transactionType of cash. This switch structure would end up executing the same block of code for both cash and atm and a different block for charge.

Nothing is special about a switch statement — actually, it performs in the same way as several if and else instructions:

```
if [(aTransaction returnType) == cash] {
[europeBudget spendDollars:[aTransaction returnAmount]];
} else {
if [(aTransaction returnType) == charge] {
[europeBudget chargeForeignCurrency:
[aTransaction returnAmount] doubleValue]];
} else {
//equivalent of default
}
}
```

If you don't want default behavior, you could even use a series of if statements, as shown here:

```
if [(aTransaction returnType) == cash] {
[europeBudget spendDollars:[aTransaction returnAmount]];
}
if [(aTransaction returnType) == charge] {
[europeBudget chargeForeignCurrency:
[aTransaction returnAmount] doubleValue]];
}
```