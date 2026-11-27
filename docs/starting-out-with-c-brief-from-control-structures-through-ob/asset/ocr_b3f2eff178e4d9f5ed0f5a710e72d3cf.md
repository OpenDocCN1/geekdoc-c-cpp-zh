```
19	cout << "at the same time with the same beginning\n";
20	cout << "inventory. What was the beginning inventory? ";
21	cin >> begInv;
22
23	// Set each store's inventory.
24	store1 = store2 = store3 = begInv;
25
26	// Get the number of widgets sold at store 1.
27	cout << "How many widgets has store 1 sold? ";
28	cin >> sold; // Adjust store 1's inventory.
29	store1 -= sold;
30
31	// Get the number of widgets sold at store 2.
32	cout << "How many widgets has store 2 sold? ";
33	cin >> sold;
34	store2 -= sold; // Adjust store 2's inventory.
35
36	// Get the number of widgets sold at store 3.
37	cout << "How many widgets has store 3 sold? ";
38	cin >> sold;
39	store3 -= sold; // Adjust store 3's inventory.
40
41	// Display each store's current inventory.
42	cout << "\nThe current inventory of each store:\n";
43	cout << "Store 1: " << store1 << endl;
44	cout << "Store 2: " << store2 << endl;
45	cout << "Store 3: " << store3 << endl;
46	return 0;
47	}
```

```
Program Output with Example Input Shown in Bold
One week ago, 3 new widget stores opened
at the same time with the same beginning
inventory. What was the beginning inventory? 100 [Enter]
How many widgets has store 1 sold? 25 [Enter]
How many widgets has store 2 sold? 15 [Enter]
How many widgets has store 3 sold? 45 [Enter]

The current inventory of each store:
Store 1: 75
Store 2: 85
Store 3: 55
```

More elaborate statements may be expressed with the combined assignment operators.

Here is an example:

```
result *= a + 5;
```

In this statement, result is multiplied by the sum of a + 5. When constructing such statements, you must realize the precedence of the combined assignment operators is lower than that of the regular math operators. The statement above is equivalent to

```
result = result * (a + 5);
```