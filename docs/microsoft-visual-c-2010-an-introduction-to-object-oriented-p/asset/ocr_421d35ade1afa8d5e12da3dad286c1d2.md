However, this logic will result in every customer receiving the 10% discount because every salesCode is either not 'A' or not 'B'. For example, a salesCode of 'A' is not 'B'. The statement above is always true. The correct statement is either one of the following:

```
if(salesCode != 'A' && salesCode != 'B')
discount = 0.10;
```

```
if(!(salesCode == 'A' || salesCode == 'B'))
discount = 0.10;
```

In the first example, if the salesCode is not 'A' and it also is not 'B', then the discount is applied correctly. In the second example, if the salesCode is 'A' or 'B', the inner Boolean expression is true, and the NOT operator (!) changes the evaluation to false, not applying the discount for 'A' or 'B' sales. You also could avoid the confusing negative situation by asking questions in a positive way, as in the following:

```
if(salesCode == 'A' || salesCode == 'B')
discount = 0;
else
discount = 0.10;
```

Watch the video Avoiding Common Decision Errors.

# Avoiding Common Errors When Making Decisions

+   1. If you want to display “OK” when userEntry is 12 and when it is 13, then the following is a usable C# statement:
+   if(userEntry == 12 && userEntry == 13)
+   Console.WriteLine("OK");

+   2. If you want to display “OK” when userEntry is 20 or when highestScore is at least 70, then the following is a usable C# statement:
+   if(userEntry == 20 || highestScore >= 70)
+   Console.WriteLine("OK");

+   3. If you want to display “OK” when userEntry is anything other than 99 or 100, then the following is a usable C# statement:
+   if(userEntry != 99 && userEntry != 100)
+   Console.WriteLine("OK");

The false statement is #1. If you want to display “OK,” when userEntry is 12 and when it is 13, then you want to display it when it is either 12 or 13 because it cannot be both simultaneously. The expression userEntry == 12 && userEntry == 13 can never be true. The correct Boolean expression is userEntry == 12 || userEntry == 13.