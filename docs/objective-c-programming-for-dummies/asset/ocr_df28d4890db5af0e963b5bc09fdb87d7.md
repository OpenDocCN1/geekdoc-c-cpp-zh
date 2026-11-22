+   b. Execute the break statement, which causes a jump to the end of the switch structure.

+   3. If expression is not equal to constant1, see whether expression is equal to constant2. If it is:

+   a. Execute Statement(s) to execute for case 2 until it reaches a break statement.

+   b. Execute the break statement, which causes a jump to the end of the switch structure.

+   4. If expression does not match any of the constants (you can include as many case labels as values you want to check), the program will execute Default statement(s) if a default exists (which is optional).

In this case, the expression used by the switch statement is the transactionType (the constant used to "do the switch") returned by the returnType method. transactionType is the enum you defined in Transaction.h (in Listing 9-1):

```
typedef enum (cash, charge) transactionType;
```

If the transaction type returned is cash, the switch statement executes the instructions under the cash case:

```
case cash:
    [europeBudget spendDollars: [aTransaction returnAmount]];
    break;
```

The break statement causes execution to transfer to the end of the switch structure. But because the switch statement is in the array enumerator block

```
for (Transaction * aTransaction in transactions) {
```

the next Transaction object in the array is fetched, and the switch statement is executed again. This goes on until all the Transaction objects in the transactions array are processed.

As you can see, the switch statement uses labels (case cash:, for example). A label is made up of a valid identifier followed by a colon (:). This is why you need the break statement. If no breaks exist, all the statements following the label (case cash:) will be executed until the end of the switch block or a break statement is reached.