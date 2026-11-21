# # DISPLAY 2.12 A while Loop

```
```cpp
#include <iostream>
using namespace std;
int main( )
{
   int count_down;
   cout << "How many greetings do you want? ";
   cin >> count_down;
   while (count_down > 0)
   {
      cout << "Hello ";
      count_down = count_down - 1;
   }
   cout << endl;
   cout << "That's all!\n";
   return 0;
}
```
```

# ## Sample Dialogue 1

![](bbox=[0.16, 0.47, 0.54, 0.53])

# ## Sample Dialogue 2

![](bbox=[0.16, 0.59, 0.54, 0.65])

# ## Sample Dialogue 3

![](bbox=[0.16, 0.7, 0.72, 0.76])

```
```cpp
cout << "Hello ";
count_down = count_down - 1;
```
```

Therefore, every time the loop body is repeated, "Hello " is output and the value of the variable count_down is decreased by one. After the computer repeats the loop body three times, the value of count_down is decreased to 0