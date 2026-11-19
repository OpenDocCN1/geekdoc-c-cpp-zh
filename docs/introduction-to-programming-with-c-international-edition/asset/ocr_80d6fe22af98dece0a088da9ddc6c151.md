The complete program is given in Listing 7.2.

# LISTING 7.2 LottoNumbers.cpp

```
#include <iostream>
using namespace std;
int main()
{
   bool isCovered[99];
   int number; // number read from a file
   // Initialize the array
   for (int i = 0; i < 99; i++)
      isCovered[i] = false;
   // Read each number and mark its corresponding element covered
   cin >> number;
   while (number != 0)
   {
      isCovered[number - 1] = true;
      cin >> number;
   }
   // Check if all covered
   bool allCovered = true; // Assume all covered initially
   for (int i = 0; i < 99; i++)
   {
      if (!isCovered[i])
      {
         allCovered = false; // Find one number not covered
         break;
      }
   }
   // Display result
   if (allCovered)
      cout << "The tickets cover all numbers" << endl;
   else
      cout << "The tickets don't cover all numbers" << endl;
   return 0;
}
```

![](bbox=[0.75, 0.11, 0.85, 0.16])

Suppose you have created a text file named LottoNumbers.txt that contains the input data 2 5 6 5 4 3 23 43 2 0. You can run the program using the following command:

```
g++ LottoNumbers.cpp -o LottoNumbers.exe
LottoNumbers.exe < LottoNumbers.txt
```

The program can be traced as follows:

| Line# | [1] | [2] | [3] | [4] | [5] | [22] | [42] | number | allCovered |
|---|---|---|---|---|---|---|---|---|---|
| 11 | false | false | false | false | false | false | false | | |
| 14 | | | | | | | | 2 | |
| 17 | | | | | | true | | | |
| 18 | | | | | | | | 5 | |
| 17 | | | | | | | true | | |