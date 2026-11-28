# Program 3-11 (continued)

```
int main()
{
   int begInv,   // Beginning inventory for both stores
       sold,     // Number of widgets sold
       store1,   // Store 1's inventory
       store2;   // Store 2's inventory

   // Get the beginning inventory for the two stores
   cout << "One week ago, 2 new widget stores opened\n";
   cout << "at the same time with the same beginning\n";
   cout << "inventory. What was the beginning inventory? ";
   cin >> begInv;

   // Set each store's inventory
   store1 = store2 = begInv;

   // Get the number of widgets sold at each store
   cout << "How many widgets has store 1 sold? ";
   cin >> sold;
   store1 -= sold;   // Adjust store 1's inventory

   cout << "How many widgets has store 2 sold? ";
   cin >> sold;
   store2 -= sold;   // Adjust store 2's inventory

   // Display each store's current inventory
   cout << "\nInThe current inventory of each store:\n";
   cout << "Store 1: " << store1 << endl;
   cout << "Store 2: " << store2 << endl;
   return 0;
}
```

Program Output with Example Input Shown in Bold
One week ago, 2 new widget stores opened
at the same time with the same beginning
inventory. What was the beginning inventory? 100[Enter]
How many widgets has store 1 sold? 25[Enter]
How many widgets has store 2 sold? 15[Enter]
The current inventory of each store:
Store 1: 75
Store 2: 85

More elaborate statements may be expressed with the combined assignment operators. Here is an example:
result *= a + 5;
In this statement, result is multiplied by the sum of a + 5. Notice that the precedence
of the combined assignment operators is lower than that of the regular arithmetic
operators, so the above statement is equivalent to
result = result * (a + 5);