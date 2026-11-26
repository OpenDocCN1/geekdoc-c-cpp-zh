```
for(int index2 = ARRAY2_LEN - 1; index2 >= 0; --index2)
    cout << myNums1[index1] << " + " << MyInts2[index2] \\
    << " = " << myNums1[index1] + MyInts2[index2] << endl;

return 0;
}
```

# Output

Adding each int in myNums1 by each in myNums2:

```
0 + -1 = -1
0 + 20 = 20
-3 + 1 = -4
-3 + 20 = 17
35 + -1 = 34
35 + 20 = 55
```

+   3. You need to replace the constant integer numsToCalculate with a value fixed at 5 with code that asks the user the following:

```
cout << "How many Fibonacci numbers you wish to calculate: ";
int numsToCalculate = 0; // no const
cin >> numsToCalculate;
```

+   4. The following is a switch-case construct using enumerated constants that tells if a color is in the rainbow:

```
#include <iostream>
using namespace std;

int main()
{
   enum Colors
   {
       Violet = 0,
       Indigo,
       Blue,
       Green,
       Yellow,
       Orange,
       Red,
       Crimson,
       Beige,
       Brown,
       Peach,
   }
```