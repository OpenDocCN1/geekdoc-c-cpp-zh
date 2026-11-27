```
// This program demonstrates a recursive function that finds
// and counts all possible combinations of coin values to
// make a specified amount of change.

#include <iostream>
using namespace std;

const int COIN_SIZE = 6;
const int coinValues[] = { 1, 5, 10, 25, 50, 100};

//********************************************************************
// This function returns the number of ways to make change *
// for an amount if we can only use coinValues in the array *
// up to and including a certain largestIndex. *
//********************************************************************
int makeChange(int amount, int largestIndex)
{
// Don't use coin values bigger than amount.
while(coinValues[largestIndex] > amount)
largestIndex--;

if (amount == 0 || largestIndex == 0)
return 1;

// Number of ways to make change for amount.
int numWays = 0;

// Number of coins of largest index to use.
int number = 0;
```