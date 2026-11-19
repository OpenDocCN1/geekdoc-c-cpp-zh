```
7 double purchaseAmount;
8 cout << "Enter purchase amount: ";
9 cin >> purchaseAmount;
10 double tax = purchaseAmount * 0.06;
11 cout << "Sales tax is " << static_cast<int>(tax * 100) / 100.0;
12 return 0;
13 }
14 }
15
```

![](bbox=[0.26, 0.24, 0.9, 0.3])

| Line# | purchaseAmount | tax | Output |
|---|---|---|---|
| 7 | Undefined | | |
| 9 | 197.55 | | |
| 11 | | 11.853 | |
| 12 | | | Sales tax is 11.85 |

# formatting numbers

Variable purchaseAmount stores the purchase amount entered by the user (lines 7–9). Suppose the user entered 197.55. The sales tax is 6% of the purchase, so the tax is evaluated as 11.853 (line 11). The statement in line 12 displays the tax 11.85 with two digits after the decimal point. Note that

```
tax * 100 is 1185.3
static_cast<int>(tax * 100) is 1185
static_cast<int>(tax * 100) / 100.0 is 11.85
```

So, the statement in line 12 displays the tax 11.85 with two digits after the decimal point.

+   2.25 Can different types of numeric values be used together in a computation?
+   2.26 What does an explicit casting from a double to an int do with the fractional part of the double value? Does casting change the variable being cast?
+   2.27 Show the following output:
+   ```cpp
+   double f = 12.5;
+   int i = f;
+   cout << "f is " << f << endl;
+   cout << "i is " << i << endl;
+   ```
+   2.28 If you change `static_cast<int>(tax * 100) / 100.0` to `static_cast<int>(tax * 100) / 100` in line 12 in Listing 2.10, what will be the output for the input purchase amount of 197.556?
+   2.29 Show the printout of the following code:
+   ```cpp
+   double amount = 5;
+   cout << amount / 2 << endl;
+   cout << 5 / 2 << endl;
+   ```