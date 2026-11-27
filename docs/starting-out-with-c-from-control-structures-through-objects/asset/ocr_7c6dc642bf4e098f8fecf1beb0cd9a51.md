If you have never seen this type of statement before, it might cause some initial confusion because the same variable name appears on both sides of the assignment operator. Table 3-8 shows other examples of statements written this way.

# Table 3-8 (Assume x = 6)

| Statement | What It Does | Value of x After the Statement |
|---|---|---|
| x = x + 4; | Adds 4 to x | 10 |
| x = x - 3; | Subtracts 3 from x | 3 |
| x = x * 10; | Multiplies x by 10 | 60 |
| x = x / 2; | Divides x by 2 | 3 |
| x = x % 4; | Makes x the remainder of x / 4 | 2 |

These types of operations are very common in programming. For convenience, C++ offers a special set of operators designed specifically for these jobs. Table 3-9 shows the combined assignment operators, also known as compound operators, and arithmetic assignment operators.

# Table 3-9

| Operator | Example Usage | Equivalent to |
|---|---|---|
| += | x += 5; | x = x + 5; |
| -= | y -= 2; | y = y - 2; |
| *= | z *= 10; | z = z * 10; |
| /= | a /= b; | a = a / b; |
| %= | c %= 3; | c = c % 3; |

As you can see, the combined assignment operators do not require the programmer to type the variable name twice. Also, they give a clear indication of what is happening in the statement. Program 3-11 uses combined assignment operators.

```
# Program 3-11

```cpp
// This program tracks the inventory of three widget stores
// that opened at the same time. Each store started with the
// same number of widgets in inventory. By subtracting the
// number of widgets each store has sold from its inventory,
// the current inventory can be calculated.
#include <iostream>
using namespace std;

int main()
{
   int begInv, // Beginning inventory for all stores
       sold,   // Number of widgets sold
       store1, // Store 1's inventory
       store2, // Store 2's inventory
       store3; // Store 3's inventory

   // Get the beginning inventory for all the stores.
   cout << "One week ago, 3 new widget stores opened\n";
```
```