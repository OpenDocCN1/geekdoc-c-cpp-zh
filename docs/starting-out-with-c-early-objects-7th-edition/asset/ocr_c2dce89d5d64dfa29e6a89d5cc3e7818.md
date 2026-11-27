```
// This program demonstrates the postfix and prefix
// modes of the increment and decrement operators.
#include <iostream>
using namespace std;

int main()
{
   int num = 4;

   // Illustrate postfix and prefix ++ operator
   cout << num << " ";        // displays 4
   cout << num++ << " ";      // displays 4, then adds 1 to num
   cout << ++num << " ";      // adds 1 to num, then displays 6
   cout << num << endl;       // displays 6

   // Illustrate postfix and prefix -- operator
   cout << num << " ";        // displays 6
   cout << num-- << " ";      // displays 6, then subtracts 1 from num
   cout << --num << " ";      // subtracts 1 from num, then displays 4
   cout << num << endl;       // displays 4

   return 0;
}
```

```
Program Output
4 4 5 6
6 4 5 6
```

Let's analyze the statements in this program. In line 8, num is initialized with the value 4, so the cout statement in line 11 displays 4. Then, line 12 increments num by 1, making its value 5. So, the cout statement is used in prefix mode, the value 4 is first sent to cout, and then 1 is added to num, making its value 5.

When line 13 executes, num will hold the value 5, so 5 is displayed. Then, line 14 sends the expression ++num to cout. Because the ++ operator is used in prefix mode, 1 is first added to num (making it 6), and then the value 6 is sent to cout. This same sequence of events happens in lines 17 through 20, except the -- operator is used.

For another example, look at the following code:
int x = 2;