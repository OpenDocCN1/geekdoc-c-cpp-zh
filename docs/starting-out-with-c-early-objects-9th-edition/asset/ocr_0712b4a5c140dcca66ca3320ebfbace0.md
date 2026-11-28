# Program 14-10 (continued)

```
8 const int COIN_SET_SIZE = 6;
9 const int coinValues[] = {1, 5, 10, 25, 50, 100};
10
11 /********************************************************************
12 // This function returns the number of ways to make change *
13 // for an amount if we can only use coinValues in the array *
14 // for positions 0 through largestIndex *
15 /********************************************************************
16
17 int mkChange(int amount, int largestIndex)
18 {
19 // Don't use coin values bigger than amount
20 while(coinValues[largestIndex] > amount)
21 largestIndex--;
22
23 if (amount == 0 || largestIndex == 0)
24 return 1;
25
26 // Number of ways to make change for amount
27 int nWays = 0;
28 // Number of coins of largest index to use
29 int nCoins = 0 ;
30
31 while (nCoins <= amount/coinValues[largestIndex])
32 {
33 int amountLeft;
34 amountLeft = amount - nCoins * coinValues[largestIndex];
35
36 // Add the number of ways to make change with nCoins
37 // of the largest index
38 nWays = nWays + mkChange(amountLeft, largestIndex-1);
39
40 nCoins++;
41 }
42 return nWays;
43 }
44
45 int main( )
46 {
47 // Display possible coin values
48 cout << "Here are the valid coin values, in cents: ";
49 for (int index = 0; index < COIN_SET_SIZE; index ++)
50 cout << coinValues[index] << " ";
51 cout << endl;
52
53 // Get input from user
54 int amount;
55 cout << "Enter the amount of cents to make change for: ";
56 cin >> amount;
57
```