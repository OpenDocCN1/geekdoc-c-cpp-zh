| If the customer purchases this many books... | This many coupons are given |
|---|---|
| 1 | 1 |
| 2 | 1 |
| 3 | 2 |
| 4 | 2 |
| 5 | 3 |
| 10 | 3 |

```
if (quantityOnHand == 0)
    cout << "Out of stock \\n";
else if (quantityOnHand < 10)
    cout << "Reorder \\n";
```

```
if (quantityOnHand == 0)
    cout << "Out of stock \\n";
else if (quantityOnHand < 10)
    cout << "Reorder \\n";
else
    cout << "Quantity OK \\n";
```

+   A) Zero
+   B) Zero Ten
+   C) Zero Ten Twenty
+   D) Nothing is displayed

+   A) Good luck in the rest of your games.
+   B) You are the champions.
+   C) You have won more than 50% of your games.

| Logical Expression | Result (True or False) |
|---|---|
| true && false | false |
| true && true | true |
| false && false | false |
| true || false | true |
| true || true | true |
| false || false | false |
| !true | false |
| !false | true |

T, F, T, T, T

True (&& is done before ||)

```
if (!activeEmployee)
```

```
if (speed >= 0 && speed <= 200)
    cout << "The number is valid. \\n";
```