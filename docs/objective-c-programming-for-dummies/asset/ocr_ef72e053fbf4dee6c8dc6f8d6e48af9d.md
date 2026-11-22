4. Click the Run button on the Project Window toolbar to build and run the application.

Your output in the Debugger Console should look like this:

```
Converting 100.00 US dollars into foreign currency
leaves $900.00
Converting 200.00 US dollars into foreign currency
leaves $700.00
Charging 100.00 US dollars into foreign currency leaves $575.00
Converting 100.00 US dollars into foreign currency
leaves $1900.00
Charging 100.00 in foreign currency leaves $1750.00
```

Let me explain what you did here. First, you added

```
NSMutableArray *europeTransactions = { [NSMutableArray
alloc] initWithCapacity:1];
```

This allocates and initializes the mutable array for you. As I said, when you
create a mutable array, you have to estimate the maximum size, which helps
optimization. This is just a formality, and whatever you put here does not
limit the eventual size.

To make it (a little) more interesting, you created two NSNumber objects

```
NSNumber *europeDollarTransaction = @100.00;
NSNumber *europeDollarTransaction2 = @200.00;
```

and added both to the array

```
[ europeTransactions addObject:europeDollarTransaction];
[ europeTransactions addObject:europeDollarTransaction2];
```

The next thing you should notice is that you deleted

```
[europeBudget spendDollars:numberDollarsInEuroland];
```

Instead, you're going to go through the array and send a spendDollars:
message for each object:

```
for (NSNumber *aTransaction in europeTransactions) {
    [europeBudget spendDollars:aTransaction];
}
```

As I explain, this takes each entry (for) in the array (in europeTransactions) and copies it into the variable that you have declared (NSNumber *
aTransaction). You then get the value as an NSNumber (aTransaction)