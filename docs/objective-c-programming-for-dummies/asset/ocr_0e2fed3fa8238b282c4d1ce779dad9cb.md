```
```
[transactions addObject:aTransaction];
n++;
} while (n < 3);
```
```

Changing the name prepares you for Chapter 10, where you manage all transactions in a single array, regardless of transaction type or destination — which will significantly reduce the complexity of the program. You created a transactions array with the new transactions.

+   5. You changed the type in the enumerator from NSNumber to Transaction to reflect the new object type that is now in the array.

+   6. You replaced

```
```
[europeBudget spendDollars:aTransaction];
```
```

with the new switch structure:

```
```
switch ([aTransaction returnType]) {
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
```

+   7. You deleted the following line of code because you don't need it anymore (the chargeForeignCurrency is now in the switch statement):

```
```
//[europeBudget chargeForeignCurrency:numberEuros];
```
```

# # Building the New Application

So that you can admire all the work you've done, it is time to build the application.

Click the Run button on the Project Window toolbar to build and run the application.

You should see the following in the Debugger Console: